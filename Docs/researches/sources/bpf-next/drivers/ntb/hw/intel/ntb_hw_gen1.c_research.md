# Research: sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen1.c

Source group: `group-002928-d56f44fbeb7c`
Grouped report: `Docs/researches/groups/group-002928-d56f44fbeb7c_research.md`

## `sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen1.c`
Primary Intel NTB driver implementation and common control path for Gen1, with shared abstractions reused by Gen3/Gen4.

- Exposes module parameters for B2B memory-window selection/sharing and explicit Xeon B2B translated addresses; these are important runtime knobs for broken/default hardware configurations.
- The `intel_ntb_dev` abstraction is driven through per-generation register vtables: `intel_ntb_reg`, `intel_ntb_alt_reg`, and `intel_ntb_xlat_reg`. Common helpers such as `ndev_db_read`, `ndev_db_write`, `ndev_spad_read`, `ndev_init_isr`, and `intel_ntb_mw_get_align` operate through these tables.
- Unsafe-hardware handling is explicit. `ndev_reset_unsafe_flags`, `ndev_is_unsafe`, and `ndev_ignore_unsafe` propagate hardware errata into NTB API behavior, especially for doorbells and scratchpads.
- Interrupt setup attempts MSI-X first, then MSI, then shared INTx. Vector grouping is abstracted by `ndev_vec_mask`, `db_vec_shift`, and `db_link_mask`.
- DebugFS support (`ndev_ntb_debugfs_read`) dumps topology, B2B layout, link status, MW sizing, doorbell state, translation registers, and some hardware error registers. `ndev_debugfs_read` dispatches to Gen1/Gen3/Gen4-specific readers.
- Common NTB API callbacks cover memory windows, link control, doorbells, scratchpads, peer addressing, and registration. `intel_ntb_ops` is the Gen1/default ops table.
- Gen1/Xeon-specific logic includes `xeon_poll_link`, `xeon_ppd_topo`, `xeon_setup_b2b_mw`, `xeon_init_ntb`, and `xeon_init_dev`. These functions decode the PPD topology bits, configure split BAR behavior, handle multiple errata classes, and set up B2B register reachability.
- Probe path `intel_ntb_pci_probe` allocates `intel_ntb_dev`, dispatches by detected generation, initializes PCI/MMIO, generation-specific device state, resets unsafe flags, primes link state, creates DebugFS, and registers with the NTB core.
- Dependencies/integration: relies on the NTB subsystem, Linux PCI/IRQ APIs, and generation-specific ops exported by `ntb_hw_gen3.c` and `ntb_hw_gen4.c`.
- Risks: error-handling spans shared and generation-specific init, so ordering is delicate. The B2B path mutates `mw_count` and overlays peer register access through a selected MW, which is easy to misread. Some behavior is intentionally parameter-driven because hardware defaults are unreliable.
- Study notes: treat this file as both “Gen1 support” and “common Intel NTB framework.” Follow the vtable fields from `intel_ntb_dev` to understand how newer generations reuse the same API surface.
