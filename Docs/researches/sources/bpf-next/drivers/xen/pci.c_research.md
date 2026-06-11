# Research: sources/bpf-next/drivers/xen/pci.c

Source group: `group-003519-4a06e1c11b58`
Grouped report: `Docs/researches/groups/group-003519-4a06e1c11b58_research.md`

## `sources/bpf-next/drivers/xen/pci.c`
Purpose: registers/unregisters PCI devices with the Xen hypervisor, reports MMCONFIG reservations, exposes device reset notification, and optionally tracks domain ownership in dom0.

Important symbols/configuration:
- `xen_add_device()` and `xen_remove_device()` choose among newer segment-aware physdev ops and older legacy/extfn paths.
- `pci_seg_supported` is runtime-downgraded if the newer PCI-segment hypercall interface returns `-ENOSYS`.
- `xen_reset_device()` notifies Xen of FLR-style reset.
- Under `CONFIG_XEN_DOM0`, a small owner registry maps `pci_dev` to domain ids.

Dependencies:
- Xen physdev hypercalls, Linux PCI core/notifier APIs, and optional ACPI NUMA/PXM lookup.
- MMCONFIG reporting depends on `pci_mmcfg_list` and x86 MMCONFIG support.

Integration role:
- Ensures Xen knows about PCI topology changes relevant to passthrough and MSI/MSI-X behavior.
- Hooks into PCI bus notifications at `arch_initcall`.

Risks:
- Segment handling is constrained by 16-bit hypercall ABI fields.
- Fallback behavior differs for ARI devices and SR-IOV VFs.
- Failure to notify Xen is non-fatal but may break passthrough/MSI functionality.

Study notes:
- Read `xen_add_device()` carefully; most complexity is compatibility handling across hypervisor interfaces and PCI topologies.
- The owner-tracking list is independent from hypervisor registration.
