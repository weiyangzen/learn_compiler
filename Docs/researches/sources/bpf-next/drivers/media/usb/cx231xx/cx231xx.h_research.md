# Research: sources/bpf-next/drivers/media/usb/cx231xx/cx231xx.h

Source group: `group-002246-e1ea7a440301`
Grouped report: `Docs/researches/groups/group-002246-e1ea7a440301_research.md`

## `sources/bpf-next/drivers/media/usb/cx231xx/cx231xx.h`
- Purpose: central internal header for the cx231xx driver family, defining device/board state, stream control structs, shared constants, and inter-module function prototypes.
- Important symbols: `struct cx231xx` is the top-level device object; `struct cx231xx_dmaqueue` carries parser/copy state shared by video and VBI; `struct cx231xx_video_mode` groups queue state plus isoc/bulk transport config; `struct cx231xx_board` describes board-specific wiring and capabilities.
- Dependencies: pulls in USB, V4L2, vb2-vmalloc, RC, cx2341x, and local register/config headers (`cx231xx-reg.h`, `cx231xx-pcb-cfg.h`, `cx231xx-conf-reg.h`).
- Integration role: defines the in-driver ABI between core, I2C, video, VBI, audio, DVB, and board-setup code. The register header is surfaced through this file to most other cx231xx modules.
- Risks: very high coupling; many modules depend on internals of `struct cx231xx`. The `INPUT(nr)` macro implicitly requires a local variable named `dev`, which is convenient but brittle. There are also repeated declarations (`cx231xx_init_extension`, `cx231xx_close_extension`) that suggest header sprawl.
- Study notes: `video_mode`, `vbi_mode`, and `sliced_cc_mode` all reuse the same `cx231xx_video_mode` transport structure; `USE_ISO` selects whether video uses isochronous vs bulk, while VBI code in this subset uses bulk.
