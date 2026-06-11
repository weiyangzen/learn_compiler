# Research: sources/bpf-next/drivers/media/pci/cobalt/m00514_syncgen_flow_evcnt_memmap_package.h

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/m00514_syncgen_flow_evcnt_memmap_package.h`
- Purpose: generated ABI for output sync generator / flow-control / event-counter block.
- Important symbols: timing registers for H/V sync/backporch/active/frontporch, `error_color`, `rd_status`, `rd_evcnt_count`; control bits for syncgen load/enable, output enable, event counter, and 16bpp format.
- Dependencies: programmed by `cobalt_enable_output()` and queried in `cobalt_log_status()`.
- Integration role: hardware programming model for HDMI output timing generation.
- Study notes: driver supports output `YUYV` and `BGR32`; `FORMAT_16_BPP` distinguishes those cases.
