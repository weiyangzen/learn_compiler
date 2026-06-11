# Research: sources/bpf-next/drivers/tty/hvc/hvcs.c

Source group: `group-003373-98b8a6bb7f1f`
Grouped report: `Docs/researches/groups/group-003373-98b8a6bb7f1f_research.md`

## `sources/bpf-next/drivers/tty/hvc/hvcs.c`
- Purpose: separate tty driver for IBM Hypervisor Virtual Console Server adapters, not just local HVC consoles; it connects a server-side virtual terminal to partner guest consoles.
- Important symbols/configuration: module version `1.3.3`, default/max device counts, `struct hvcs_struct`, global `hvcs_task`, index allocator `hvcs_index_list`, sysfs attributes for partner state and driver-wide `rescan`.
- Dependencies: VIO bus, hypervisor server APIs (`hvcs_get_partner_info`, `hvcs_register_connection`, `hvcs_free_connection`), tty core, interrupt handling, and a shared page buffer for partner-info queries.
- Integration role: probes `serial-server/hvterm2` devices, lazily initializes the tty driver on first use, exposes `/dev/hvcs*`, and uses `khvcsd` plus IRQ callbacks to shuttle data and connection state.
- Risks and study notes: heavy manual lifecycle management (`port.count`, `port.tty`, `destroyed` completion, IRQ enable/disable) makes hotplug/open/close races the main study area; partner selection is firmware-driven and can require explicit sysfs rescans; driver capacity is fixed at init from module parameter/default.
