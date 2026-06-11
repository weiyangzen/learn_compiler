# Research: sources/bpf-next/include/xen/interface/physdev.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/interface/physdev.h`
- Purpose: public physical-device hypercall ABI for IRQ, PIRQ, APIC, PCI, MSI/MSI-X, and related dom0 hardware management.
- Important symbols: many `PHYSDEVOP_*` command numbers; structs like `physdev_eoi`, `physdev_map_pirq`, `physdev_manage_pci_ext`, `physdev_pci_device_add`, `pci_device_reset`, `physdev_dbgp_op`; status flags `XENIRQSTAT_*`.
- Dependencies/integration: uses Xen core types such as `domid_t`, `xen_ulong_t`; tied to `__HYPERVISOR_physdev_op`.
- Risks: this is ABI-heavy and contains legacy compatibility aliases plus obsolete operations. Several structs use flexible-array or compiler-specific zero-length array patterns, which matters for user/kernel ABI consumers.
- Study notes: separate old compat wrapper `struct physdev_op` from current per-command structs; they coexist for interface-version compatibility.
