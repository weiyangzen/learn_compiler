# Research: sources/bpf-next/drivers/soc/xilinx/Kconfig

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/xilinx/Kconfig`
- Purpose: defines Xilinx SoC support options for ZynqMP power management and the event manager.
- Important symbols/configuration: `CONFIG_ZYNQMP_POWER` depends on `PM && ZYNQMP_FIRMWARE`, selects mailbox/IPI helpers; `CONFIG_XLNX_EVENT_MANAGER` depends on `ZYNQMP_FIRMWARE` and defaults to it.
- Dependencies/integration: controls `zynqmp_power.o` and `xlnx_event_manager.o`.
- Risks: none in-file.
- Study notes: event-manager support is framed as a firmware-mediated callback/notification path.
