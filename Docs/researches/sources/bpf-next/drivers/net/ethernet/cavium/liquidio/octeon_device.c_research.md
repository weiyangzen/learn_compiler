# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_device.c

Source group: `group-002425-84b103087881`
Grouped report: `Docs/researches/groups/group-002425-84b103087881_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_device.c`
- Purpose: shared device-core implementation: default config tables, global device registry, device allocation/free, dispatch registration, minimal queue setup, PCI window access, and common core-init parsing.
- Important symbols: `default_*_conf` tables, `octeon_allocate_device`, `octeon_free_device_mem`, `octeon_register/deregister_device`, `octeon_allocate/free_ioq_vector`, `octeon_setup_instr_queues`, `octeon_setup_output_queues`, `octeon_init_dispatch_list`, `octeon_register_dispatch_fn`, `octeon_core_drv_init`, `lio_pci_readq/writeq`, `octeon_mem_access_ok`, `lio_enable_irq`.
- Configuration/protocol: selects config by `chip_id` and card type; CN23xx PF and VF both reuse `default_cn23xx_conf`; state names in `oct_dev_state_str` must match `OCT_DEV_*` numeric values from the header.
- Dependencies: sits under both PF and VF drivers, relying on chip-specific structs and register headers (`cn66xx_*`, `cn23xx_*`) plus queue and response subsystems.
- Integration role: provides the common object model and hardware-independent services that `lio_vf_main.c` builds on. It also owns the opcode dispatch table used by `octeon_droq.c`.
- Risks: global `octeon_device[]`/refcount/fw-state arrays are central shared state; only the first IQ/OQ are initialized here, so later queue expansion is handled elsewhere; registration shares adapter refcounts by `(bus,dev)` rather than full function identity.
- Study notes: start with the default config objects, then read allocation/registry flow, then the dispatch subsystem, and finally `octeon_core_drv_init()` to see how firmware capability data is imported.
