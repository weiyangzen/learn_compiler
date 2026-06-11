# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-is.h

Source group: `group-002210-34cd4b755750`
Grouped report: `Docs/researches/groups/group-002210-34cd4b755750_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-is.h`
Purpose: central internal header for the FIMC-IS driver. Important symbols/configuration: firmware/setfile names and memory map constants, clock IDs, state bits, core structs (`fimc_is`, firmware/memory/setfile/command/state helpers), and inline MMIO/barrier helpers such as `mcuctl_write()`, `pmuisp_write()`, and `fimc_is_set_param_bit()`. Dependencies: pulls in ISP, command, sensor, param, and regs headers plus V4L2/vb2 basics. Integration role: shared contract tying together firmware protocol code, IRQ code, sensor config, and ISP subdevice code. Risks/study notes: `fimc_is_set_param_bit()` always targets `p_region_index[0]`, so callers handling parameters above bit 31 must bypass it or extend it; the header codifies several memory offsets and size assumptions that must match firmware exactly.
