# Research: sources/bpf-next/drivers/soc/xilinx/Makefile

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/xilinx/Makefile`
- Purpose: builds Xilinx power and event-management drivers.
- Important symbols/configuration: `obj-$(CONFIG_ZYNQMP_POWER) += zynqmp_power.o`, `obj-$(CONFIG_XLNX_EVENT_MANAGER) += xlnx_event_manager.o`.
- Dependencies/integration: bound directly to the two Xilinx Kconfig symbols.
- Risks: none.
- Study notes: standard per-symbol object selection.
