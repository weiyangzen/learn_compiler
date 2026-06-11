# Research: sources/bpf-next/drivers/pci/tsm.c

Source group: `group-002964-3ab0c1be9f54`
Grouped report: `Docs/researches/groups/group-002964-3ab0c1be9f54_research.md`

## `sources/bpf-next/drivers/pci/tsm.c`
- Purpose: PCI-side integration for TSM/TEE Device Interface Security Protocol workflows, connecting PCI devices to platform `tsm_dev` providers for link authentication and device security management.
- Important symbols:
  - Global coordination: `pci_tsm_rwsem`, `pci_tsm_link_count`, `pci_tsm_devsec_count`.
  - Context discovery: `find_dsm_dev()`, `pf0_dev_get()`, `is_dsm()`, `has_tee()`, `to_pci_tsm_pf0()`.
  - Function walking helpers: `pci_tsm_walk_fns()` / `_reverse()` traverse PFs, VFs, and downstream devices managed by a DSM.
  - Sysfs interface: `connect`, `disconnect`, `bound`, `dsm`, plus `authenticated` attribute and visibility gating via `pci_tsm_attr_group` / `pci_tsm_auth_attr_group`.
  - Binding and guest I/O: `pci_tsm_bind()`, `pci_tsm_unbind()`, `pci_tsm_guest_req()`.
  - Provider lifecycle: `pci_tsm_register()`, `pci_tsm_unregister()`, `pci_tsm_init()`, `pci_tsm_destroy()`.
  - Constructors exported for TSM drivers: `pci_tsm_tdi_constructor()`, `pci_tsm_link_constructor()`, `pci_tsm_pf0_constructor()`, plus DOE transfer helper `pci_tsm_doe_transfer()`.
- Dependencies: `linux/tsm.h`, PCI DOE/CMA mailbox, sysfs groups, KVM attach context for TDIs, and provider callbacks in `struct pci_tsm_ops`.
- Integration role: common PCI framework layer between generic PCI devices and pluggable platform TSM implementations; handles discovery, sysfs control, bind lifetime, and propagation to subordinate functions.
- Risks:
  - Locking is intricate: global RW semaphore plus per-DSM mutex; many paths assume connect/disconnect vs probe/unbind exclusion.
  - DSM discovery rules are topology-sensitive and depend on PF0/upstream-port conventions.
  - Unbind/disconnect walks reverse order to tear down dependent functions safely; partial probe/connect failures can leave some functions unmanaged by design.
- Study notes: conceptually separate “DSM device establishes management context” from “TDI function binds to a guest/KVM”; the code models both.
