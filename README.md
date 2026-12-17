# Video-to-SOP Samples & Markdown + PDF Runbook Templates

Clean, anonymized screen-recording samples (`.mp4`), printable A4 SOP PDFs, and portable Markdown or HTML with relative PNG archives (`.zip`) for IT/MSP teams, operations leads, and customer onboarding handoffs.

![Two frames from a silent MP4, an A4 PDF with the queue reference permanently masked, and the matching HTML ZIP layouts for IT Glue and Confluence](assets/sopsheet-export-workflow.png)

## Try the redaction sample

The mock print queue uses the fictional reference `DEMO-QUEUE-4937`. It is readable in the source MP4 and replaced with opaque pixels in the two exported screenshots. The A4 PDF, Markdown ZIP and both HTML ZIPs use the same masked frames.

| File | What to check |
| :--- | :--- |
| [Silent source MP4](samples/print-queue-redacted/recording.mp4) | Compare the source frames at 00:00 and 00:03. |
| [A4 PDF](samples/print-queue-redacted/guide.pdf) | Both pages show the procedure and the masked reference. |
| [Markdown + PNG ZIP](samples/print-queue-redacted/guide-markdown.zip) | Unzip and open `guide.md` alongside `images/`. |
| [IT Glue HTML + PNG ZIP](samples/print-queue-redacted/guide-itglue-html.zip) | Unzip and open `guide.html` alongside `images/`. |
| [Confluence HTML + PNG ZIP](samples/print-queue-redacted/guide-confluence-html.zip) | Unzip and open `Runbooks/guide.html` alongside `Runbooks/guide/`. |

Both HTML layouts were checked for relative image resolution and byte-for-byte equality with the masked PNGs in the Markdown ZIP. These are sample file layouts for testing your own import workflow. Tenant imports have yet to be verified. The live free editor exports PDF and Markdown ZIP.

## See the stock-transfer walkthrough

![SOPSheet walkthrough: upload MP4, detect steps, redact PNG pixels, and export Compact A4 PDF and Markdown ZIP](assets/sopsheet-demo.gif)

> **Browser-local workflow**: Trim an existing recording, detect visual changes locally, paint numbered highlights & permanent pixel redactions onto exported PNGs, and download both a Compact/Standard A4 PDF and `guide.md` + `images/*.png`.

## What's Included

| Path | Description |
| :--- | :--- |
| `samples/stock-transfer.mp4` | Sample short screen recording demonstrating a 3-step warehouse stock transfer approval workflow. |
| `samples/stock-transfer-sop.pdf` | Matching printable A4 PDF SOP with source timestamps, step instructions, and full-width screenshots. |
| `samples/stock-transfer-sop.zip` | Portable ZIP archive containing `guide.md` + `images/step-01.png`..`step-03.png` with relative paths for knowledge-base import testing. |
| `samples/stock-transfer-markdown/guide.md` | Unzipped live-rendered preview on GitHub demonstrating how `guide.md` resolves relative `images/step-*.png` assets without expiring cloud video links. |
| `samples/filter-transfers.mp4` | Silent screen recording sample with repeated clicks for scene-change frame extraction. |
| `samples/filter-transfers-sop.pdf` & `.zip` | Matching PDF SOP and Markdown+PNG ZIP output generated from the silent recording. |

## Test Knowledge-Base Image Portability Before Paying

If you maintain runbooks in **IT Glue**, **Hudu**, **Halo KB / HaloPSA**, **Confluence**, **Notion**, or **GitHub**, download `samples/stock-transfer-sop.zip` (or browse [`samples/stock-transfer-markdown/guide.md`](samples/stock-transfer-markdown/guide.md)) to test whether your exact workspace version preserves relative PNG screenshots on import.

## What Makes a Practical SOP Export

1. **Source timestamps on every step** (`0:01.0`, `0:05.0`, `0:09.0`) so reviewers can jump straight back to the original clip.
2. **Opaque pixel redaction before export** to mask client emails, internal IPs, and tokens on screenshots before sharing.
3. **Zero vendor lock-in**: plain UTF-8 Markdown + local PNG folder + printable A4 PDF you own forever.
4. **Browser-local frame extraction**: decode and trim existing MP4/Loom recordings locally without installing desktop software or a browser extension watching live tabs.

## Generate Your Own From Any MP4 (Browser-Local)

These sample PDFs and Markdown+PNG ZIP archives were generated with **[SOPSheet](https://sopsheet.com/)** — a browser-local video-to-SOP generator:

- **Local-first privacy**: Raw MP4 and Loom recordings never leave your browser. Optional AI step-writing is **OFF by default** — keep it off for 100% local frame extraction, pixel redaction, and export.
- **Free tier (no account)**: Export branded A4 PDF and Markdown+PNG ZIP directly in your browser.
- **One-time credit pack (no subscription)**: USD $19 once for 20 unbranded 1920px guide credits (**$0.95 per guide**, credits never expire, zero per-seat monthly renewal).

- [MP4 to SOP Guide Generator](https://sopsheet.com/mp4-to-sop/)
- [Turn a Screen Recording into Markdown + PNG ZIP](https://sopsheet.com/screen-recording-to-markdown/)
- [Turn a Support Recording into an IT / MSP Runbook](https://sopsheet.com/it-msp-sop-from-video/)
- [No-Subscription Scribe Alternative](https://sopsheet.com/scribe-alternative/)
- [Folge Alternative for Existing Recordings](https://sopsheet.com/folge-alternative/)
- [Pricing & No-Renewal Pack Details](https://sopsheet.com/pricing/)

## License

Sample videos, Markdown guides, screenshots, and PDF templates in this repository are released under the MIT License for free reference, import testing, and adaptation.
