# Research: sources/bpf-next/drivers/net/ethernet/amd/pds_core/main.c

Source group: `group-002387-b06b1ce4deaf`
Grouped report: `Docs/researches/groups/group-002387-b06b1ce4deaf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/pds_core/main.c`
PCI entrypoint and top-level lifecycle for PF/VF instances: probe/remove, BAR mapping, workqueue/timer setup, SR-IOV configuration, PF vs VF initialization, aux-device creation, reset/AER handling, and module registration. Key functions are `pdsc_map_bars`, `pdsc_init_pf`, `pdsc_init_vf`, `pdsc_probe`, `pdsc_remove`, `pdsc_reset_prepare`, and `pdsc_reset_done`; dependencies include devlink, auxiliary bus, `core.c` setup/teardown, and PCI reset/error frameworks. Visible risk: the PF error path after successful `pdsc_setup`/`pdsc_teardown` still calls `pci_free_irq_vectors()` again in `err_out_unmap_bars`, which looks like double-free/unwind duplication against `pdsc_dev_uninit()`.
