# Research: sources/bpf-next/drivers/pci/hotplug/shpchp_hpc.c

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/hotplug/shpchp_hpc.c`
- Purpose: core SHPC hotplug controller implementation. It defines SHPC register/bitfield constants, MMIO/config-space accessors, command submission/waiting (`shpc_write_cmd()`, `shpc_wait_cmd()`), slot state queries, bus-speed negotiation, interrupt/poll handling, controller init (`shpc_init()`) and teardown (`shpchp_release_ctlr()`).
- Important symbols/config: `SLOT_REG()` and many SHPC bit masks encode controller ABI; `shpchp_poll_mode`/`shpchp_poll_time` switch between timer polling and IRQ mode; `ctrl->cmd_lock`, waitqueue, and `CMD_STATUS` busy bit serialize commands; AMD `PCI_DEVICE_ID_AMD_GOLAM_7450` gets a special MMIO-base path.
- Dependencies/integration/risk: depends on `shpchp.h` types/callbacks (`shpchp_handle_*`, `cleanup_slots`, logging helpers), PCI config helpers, MSI/IRQ APIs, timer/waitqueue primitives. Risk areas are hardware-state races, 1s command timeout assumptions, reserved-bit masking correctness, asymmetric failure unwinds in `shpc_init()`, and interrupt clearing/unmask ordering.
