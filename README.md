# Turn a still mascot into a looping GIF

<!-- adc-guide-date=2026-12-25 -->

Try a short mascot animation for an onboarding screen before committing to frame-by-frame production. This walkthrough adapts Ace Data Cloud’s dancing-sheep experiment to a simpler brief: a single wave that returns to the starting pose. You’ll learn what to ask Studio for and how to check the downloaded GIF locally before shipping it.

## What you need

- Access to the conversational creation workspace in [Ace Data Cloud Studio](https://studio.acedata.cloud/?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=mascot_gif_loop_readme_studio) and a GPT Image 2.6 model option that supports GIF output there.
- One mascot image you own or have permission to use. Pick a clear silhouette and a simple background, with room around the mascot for the moving limb.
- A desktop browser to preview the download. The local check below doesn’t need an API key or upload the file. Generating in Studio is a separate step; check the cost before submitting.

## 1. Make a short preview in Studio

Open conversational creation, select the GIF-capable GPT Image 2.6 option, and upload the reference image. Use an instruction like this:

> Turn the mascot in the reference into a looping GIF. Preserve its outline, colors, face, and accessories. Keep the camera and background still. Have the mascot raise one paw, wave once, then lower it back to the starting pose. Leave room around the paw so it stays in frame. Make the last pose lead naturally into the first. Do not add text or extra characters.

Start with the preview settings reported in the Ace Data Cloud experiment:

| Setting in the source | Preview target |
| --- | --- |
| `output_format` | `gif` |
| `size` | `512x512` |
| `frame_count` | `9` |
| `frame_duration_ms` | `200` |

Use those values where Studio exposes controls; otherwise state them in the request as targets. This table describes the source’s preview settings, not a standalone API payload. Nine frames at 200 ms each give a nominal **1.8 seconds per loop**. Download the result as `mascot.gif`. These are targets, not promises about the generated file.

## 2. Check the download without an API call

Save the HTML below as `check-gif.html`, open it in your browser, and select `mascot.gif`. The preview makes it easy to spot a jump between the last and first poses. The script reports the decoded dimensions and the file size; it does not measure frame timing or certify a seamless loop.

```html
<!doctype html>
<meta charset="utf-8">
<title>Local mascot GIF check</title>
<label>Choose a GIF <input id="file" type="file" accept="image/gif"></label>
<p id="report" role="status"></p>
<img id="preview" alt="Local GIF preview" hidden>
<script>
const file = document.querySelector('#file');
const report = document.querySelector('#report');
const preview = document.querySelector('#preview');
let objectUrl;
file.onchange = async () => {
  if (objectUrl) URL.revokeObjectURL(objectUrl);
  preview.hidden = true;
  const gif = file.files[0];
  if (!gif) { report.textContent = ''; return; }
  const signature = await gif.slice(0, 6).text();
  if (file.files[0] !== gif) return;
  if (!['GIF87a', 'GIF89a'].includes(signature)) {
    report.textContent = 'The selected file is not a GIF.';
    return;
  }
  preview.onload = () => {
    preview.hidden = false;
    report.textContent = `${preview.naturalWidth} × ${preview.naturalHeight}; ${gif.size} bytes`;
  };
  preview.onerror = () => { report.textContent = 'The browser could not decode this GIF.'; };
  objectUrl = URL.createObjectURL(gif);
  preview.src = objectUrl;
};
</script>
```

Expect a playing preview and a line like `512 × 512; 128304 bytes` (the byte count is illustrative). Watch at least three repeats: the mascot should stay recognizable, the paw should remain inside the canvas, and the loop should not visibly snap back. Compare the byte count against your product’s asset budget. If you ship the GIF in a UI, keep the original still as a fallback for users who prefer reduced motion.

## Troubleshooting

| What you see | What to change |
| --- | --- |
| Studio returns a still image | Check that the selected option supports GIF output and request GIF explicitly. Renaming a PNG to `.gif` will not animate it. |
| Face, colors, or accessories drift | Use a cleaner reference and ask for one motion. Keep the same source image between attempts so you can compare results. |
| The loop snaps or looks choppy | Ask the mascot to return to its starting pose and reduce the range of movement before increasing the frame count. |
| Motion is too fast | Try a longer frame duration where supported; keep the prompt and other settings fixed so you can isolate the change. |
| Output is too large or differs from the requested dimensions | Check the actual dimensions and byte count first. GIFs have their own frame and pixel budgets; don’t carry over 2K or 4K still-image settings. |

## Sources

- Ace Data Cloud: [GPT Image 2.6 GIF hands-on test](https://platform.acedata.cloud/blog/gpt-image-2-6-gif-from-still-image-to-animation?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=mascot_gif_loop_readme_source_blog) — the Studio workflow and preview parameters.
