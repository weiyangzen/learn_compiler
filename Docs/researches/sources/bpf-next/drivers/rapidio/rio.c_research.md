# Research: sources/bpf-next/drivers/rapidio/rio.c

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/rapidio/rio.c`
- Purpose: RapidIO core services layer. It owns global lists of devices/networks/mports/scanners, registration/lifecycle of nets and devices, routing-table helpers, mailbox/doorbell/port-write resource management, memory mapping wrappers, and scan orchestration.
- Important symbols: global registries `rio_devices`, `rio_nets`, `rio_mports`, `rio_scans`; lifecycle APIs `rio_alloc_net`, `rio_add_net`, `rio_add_device`, `rio_del_device`, `rio_register_mport`, `rio_unregister_mport`; messaging APIs `rio_request_inb_mbox`, `rio_request_outb_mbox`, doorbell and pwrite registration functions; routing APIs `rio_route_add_entry`, `rio_route_get_entry`, `rio_route_clr_table`; topology helpers `rio_get_comptag`, `rio_mport_get_feature`, `rio_mport_get_physefb`; scan control `rio_register_scan`, `rio_mport_scan`, `rio_init_mports`.
- Dependencies: wraps driver-provided `mport->ops` callbacks and optional switch-driver `rio_switch_ops`; uses Linux device/resource/IRQ/DMA/workqueue/list/mutex/spinlock infrastructure.
- Integration role: this is the subsystem hub. `rio-scan.c`, `rio-sysfs.c`, switch drivers, and `rio_cm.c` all build on these exported symbols.
- Risks: many callbacks depend on hardware-specific assumptions, especially outbound message ownership and port-write behavior; global locking is split across mutexes and spinlocks, so list/state consistency matters; `rio_inb_pwrite_handler()` mixes default recovery logic with driver callbacks and route tracing, making failure semantics subtle.
- Study notes: follow three axes separately: object lifecycle, fabric routing, and message/event plumbing. The standard route helpers (`rio_std_route_*`) are the generic fallback when no switch-specific ops are installed.
