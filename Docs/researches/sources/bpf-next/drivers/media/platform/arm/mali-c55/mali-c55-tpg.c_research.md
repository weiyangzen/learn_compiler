# Research: sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-tpg.c

Source group: `group-002181-d1225ccabe87`
Grouped report: `Docs/researches/groups/group-002181-d1225ccabe87_research.md`

## `sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-tpg.c`
Implements the internal test pattern generator subdevice, with format negotiation, pattern/vblank controls, and enable/disable sequencing. Important symbols are the TPG format list, `mali_c55_tpg_update_vblank()`, `mali_c55_tpg_s_ctrl()`, `mali_c55_tpg_configure()`, and `mali_c55_register_tpg()`. It depends on shared context/global register writers, runtime PM, V4L2 control infrastructure, and the ISP sink link created in `core.c`. Risks/study notes: hblank is fixed while framerate is driven through vblank, minimum vblank is derived from an undocumented timing formula, and the driver preloads bright RGB background values to avoid nearly-black default output.
