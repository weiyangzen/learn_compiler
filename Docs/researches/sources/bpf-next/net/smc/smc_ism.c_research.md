# Research: sources/bpf-next/net/smc/smc_ism.c

Source group: `group-004141-c6b5e113566b`
Grouped report: `Docs/researches/groups/group-004141-c6b5e113566b_research.md`

## `sources/bpf-next/net/smc/smc_ism.c`
Purpose: SMC-D backend for ISM/DIBS devices: device registration, DMB lifecycle, VLAN tracking, peer signaling, event/IRQ handling, and generic-netlink device dumps.

Important symbols/config:
- Global registry: `smcd_dev_list`, v2 capability flag `smc_ism_v2_capable`, system EID buffer `smc_ism_v2_system_eid`.
- DMB/VLAN APIs: `smc_ism_register_dmb`, `smc_ism_unregister_dmb`, `smc_ism_get_vlan`, `smc_ism_put_vlan`, `smc_ism_attach_dmb`, `smc_ism_detach_dmb`.
- Connection mapping for IRQ delivery: `smc_ism_set_conn`, `smc_ism_unset_conn`, `smcd_handle_irq`.
- DIBS client callbacks: `smcd_register_dev`, `smcd_unregister_dev`, `smcd_handle_event`.

Dependencies/integration:
- Provides the SMC-D half of buffer allocation and shutdown handling used from `smc_core.c`.
- Uses DIBS ops extensively; this file is the adapter between generic SMC concepts and ISM hardware semantics.

Risks:
- VLAN reference counting is manual and mixed with hardware add/del calls under spinlock.
- Event handling defers IRQ-originated device events into ordered workqueues, but connection IRQ delivery still depends on `smcd->conn[dmbno]` stability.
- The v2 system EID is architecture-specific; non-s390 currently gets zeroed data.

Study notes:
- Follow the DMB path: register/attach -> `smc_ism_set_conn` -> IRQ -> tasklet.
- Loopback/emulated ISM handling affects capability and peer-matching behavior.
