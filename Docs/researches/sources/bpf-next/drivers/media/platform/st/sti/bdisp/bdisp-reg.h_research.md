# Research: sources/bpf-next/drivers/media/platform/st/sti/bdisp/bdisp-reg.h

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/bdisp/bdisp-reg.h`
- Purpose: ABI-style hardware description for BDISP nodes and register map.
- Important symbols: `struct bdisp_node` matches the hardware node layout written into DMA memory; register offsets like `BLT_AQ1_IP`, `BLT_AQ1_LNA`, `BLT_CTL`, `BLT_ITS`; bitfields such as `BLT_INS_*`, `BLT_TTY_*`, `BLT_FCTL_*`; color-format encodings `BDISP_RGB565`, `BDISP_NV12`, `BDISP_YUV_3B`.
- Dependencies: used directly by `bdisp-hw.c`; expects Linux `u32`/`BIT()` definitions.
- Integration role: this header is the contract between software node builder and the BDISP hardware command queue.
- Risks: structure packing/layout must stay exact; comments show sparse “groups” and some fields are intentionally unused, so accidental reordering would silently break hardware.
- Study notes: understanding `BLT_INS_*` source-selection bits and `BLT_TTY_*` target/source format bits is necessary to read node construction logic.
