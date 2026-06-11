# Research: sources/bpf-next/arch/powerpc/kernel/eeh_sysfs.c

Source group: `group-000819-b0a3fb2b2482`
Grouped report: `Docs/researches/groups/group-000819-b0a3fb2b2482_research.md`

## `sources/bpf-next/arch/powerpc/kernel/eeh_sysfs.c`
- Purpose: exports EEH device/PE state through sysfs and provides a limited manual recovery hook.
- Important symbols: macro-generated read-only attributes `eeh_mode` and `eeh_pe_config_addr`; `eeh_pe_state_show()`/`eeh_pe_state_store()`; optional `eeh_notify_resume` attribute under `CONFIG_PCI_IOV && CONFIG_PPC_PSERIES`; entry points `eeh_sysfs_add_device()` / `eeh_sysfs_remove_device()`.
- Configuration/dependencies: uses `pci_dev_to_eeh_dev()`, `eeh_ops->get_state()`, `eeh_unfreeze_pe()`, OF property checks (`ibm,is-open-sriov-pf`), and `pci_get_pdn()` for resume-notify state.
- Integration role: gives userspace visibility into per-device EEH metadata and lets a frozen PE be unfrozen by writing the `eeh_pe_state` file.
- Risks: `eeh_pe_state_store()` ignores input content and simply attempts unfreeze if the PE is isolated; file creation errors are only aggregated numerically and may leave partial sysfs state behind; removal must tolerate already-removed parent kobjects.
- Study notes: `EEH_DEV_SYSFS` is used as a local “installed” bit; resume notification support is only added for selected SR-IOV PF/VF topologies.
