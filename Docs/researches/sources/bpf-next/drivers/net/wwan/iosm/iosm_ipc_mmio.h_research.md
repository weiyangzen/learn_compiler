# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mmio.h

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mmio.h`
- Purpose: declares MMIO-visible enums, capability bits, offset/container structs, and MMIO API prototypes.
- Important symbols: `enum ipc_mem_device_ipc_state`, `enum rom_exit_code`, `enum ipc_mem_exec_stage`, `struct iosm_mmio`, capability bits `DL_AGGR`, `UL_AGGR`, `UL_FLOW_CREDIT`.
- Dependencies/integration: shared across IMEM, flash, PCIe, and protocol layers; the execution-stage enum is the backbone of the driver phase machine.
- Risks/study notes: the magic stage values are externally visible ABI; note that capability booleans in `struct iosm_mmio` are latched software interpretations, not raw register values.
