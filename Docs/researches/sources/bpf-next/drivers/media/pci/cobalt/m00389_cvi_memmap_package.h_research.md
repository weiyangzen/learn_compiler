# Research: sources/bpf-next/drivers/media/pci/cobalt/m00389_cvi_memmap_package.h

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/m00389_cvi_memmap_package.h`
- Purpose: generated register ABI for the CVI block.
- Important symbols: `control`, `frame_width`, `frame_height`, `freewheel_period`, `error_color`, `status`; enable/hsync/vsync polarity and lock/error masks.
- Dependencies: used in streaming init and IRQ lock-state monitoring.
- Integration role: hardware capture-input validator that must lock before frames are considered stable.
- Study notes: `M00389_STATUS_BITMAP_LOCK_MSK` gates transition out of unstable mode.
