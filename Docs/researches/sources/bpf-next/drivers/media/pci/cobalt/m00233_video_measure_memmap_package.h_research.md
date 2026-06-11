# Research: sources/bpf-next/drivers/media/pci/cobalt/m00233_video_measure_memmap_package.h

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/m00233_video_measure_memmap_package.h`
- Purpose: generated/register-package header for the video-measure FPGA block.
- Important symbols: `struct m00233_video_measure_regmap` and masks for IRQ status, control, trigger, timeout, and init-done state.
- Dependencies: consumed by IRQ and stream-start code.
- Integration role: lets driver validate measured active area/sync timing and detect unstable input before enabling CVI/freewheel transitions.
- Risks: raw hardware ABI; any HDL change would break driver assumptions.
- Study notes: `M00233_STATUS_BITMAP_INIT_DONE_MSK` and active-area IRQ bits are central to unstable-frame handling.
