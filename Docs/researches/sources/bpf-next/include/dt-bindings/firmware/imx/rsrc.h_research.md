# Research: sources/bpf-next/include/dt-bindings/firmware/imx/rsrc.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/firmware/imx/rsrc.h`
Purpose: very large i.MX System Controller resource ID ABI plus companion clock/control enums and compatibility aliases. Important symbols are `IMX_SC_R_*` resource identifiers from CPUs, DMA channels, display, GPU/VPU, buses, MU endpoints, storage/network/audio blocks, through `IMX_SC_R_LAST`; also `IMX_SC_PM_CLK_*` clock selectors, `IMX_SC_C_*` control IDs, and alias macros mapping older names to newer canonical IDs. Dependencies/integration: SCFW/SCU IPC consumers, DT firmware nodes, and drivers use these constants as stable firmware resource handles rather than MMIO-local IDs. Risks/study notes: the header explicitly says items must never be changed or removed; alias sprawl and reused ordinal meanings across sub-enums mean callers must keep resource IDs, PM clock types, and control IDs separated.
