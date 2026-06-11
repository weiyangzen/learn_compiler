# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_main.c

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_main.c`
- Purpose: top-level PCI probe/remove, HCA init/close for Tavor and Arbel/MemFree variants, module parameters, profile validation, and global driver registration.
- Important symbols/configuration: module params `msi_x`, `tune_pci`, `debug_level`, profile knobs like `num_qp`, `num_cq`, `num_mtt`, `log_mtts_per_seg`; init paths `mthca_init_tavor()`, `mthca_init_arbel()`, `mthca_setup_hca()`, `__mthca_init_one()`, restart path `__mthca_restart_one()`.
- Dependencies: nearly every subsystem header, firmware command layer, PCI/MSI APIs, profile builder, memfree ICM helpers, and global `mthca_device_mutex`.
- Integration role: orchestrates complete device lifecycle from PCI enable/reset through FW boot, capability discovery, table setup, IRQ mode selection, RDMA registration, agent creation, and teardown.
- Risks: long error-unwind chains depend on strict ordering; MSI-X fallback retries full setup; initialization differs materially between classic Tavor and MemFree Arbel/Sinai. Firmware age warnings are informational only.
- Study notes: `mthca_dev_lim()` converts firmware limits into driver-facing caps and derives `device_cap_flags`; profile values are forced to powers of two by `mthca_validate_profile()` before PCI registration.
