# Research: sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-isp.c

Source group: `group-002181-d1225ccabe87`
Grouped report: `Docs/researches/groups/group-002181-d1225ccabe87_research.md`

## `sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-isp.c`
Implements the ISP subdevice: supported input/output media bus formats, crop handling, start/stop sequencing, stream enable/disable, frame-sync event emission, and a read-only capabilities control. Important symbols are `mali_c55_isp_fmts`, `mali_c55_isp_set_fmt()`, `mali_c55_isp_set_selection()`, `mali_c55_isp_enable_streams()`, `mali_c55_isp_init_state()`, and `mali_c55_isp_init_controls()`. It depends on the shared context writer API, parameter initialization/writing, media graph routing to sensors or the TPG, and the register definitions for input mode and raw-bypass behavior. Risks/study notes: bypass and processed paths have different code/size propagation rules; the start path writes initial config synchronously before `SAFE_START`; and the custom control exposes capability bits directly from hardware, so ABI expectations are tied to those definitions.
