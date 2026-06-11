# Research: sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-regs.h

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-regs.h`
Purpose: Register and bitfield definitions for the i.MX8 ISI channel block.

Important symbols/configuration: Defines channel control, image format selection, crop/scale registers, CSC coefficients, ROI alpha windows, input/output buffer addresses, pitch fields, interrupt/status bits, and extended address registers. Key enums include `CHNL_IMG_CTRL_FORMAT_*`, `CHNL_MEM_RD_CTRL_IMG_TYPE_*`, `CHNL_STS_*`, and chaining/source-selection fields in `CHNL_CTRL`.

Dependencies/integration: Consumed by ISI core/pipeline/video logic for MMIO programming. Encodes the ABI between driver logic and hardware.

Risks: Many fields are raw shift/mask macros with no type safety; several names imply subtle hardware semantics (`RAW10` vs `RAW16`, panic/overflow thresholds, chaining modes). Misuse would silently program wrong formats or buffer layouts.

Study notes: This header is best read beside `imx8-isi-video.c` format tables and channel helper implementations to connect V4L2 formats to `CHNL_IMG_CTRL`/`CHNL_MEM_RD_CTRL` values.
