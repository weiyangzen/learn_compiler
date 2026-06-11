# Research: sources/bpf-next/arch/s390/kvm/pci.h

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/kvm/pci.h`
- Purpose: shared types and small helpers for s390 KVM PCI passthrough.
- Important symbols: `struct kvm_zdev` binds a `zpci_dev` to a `struct kvm` and cached `zpci_fib`; `struct zpci_gaite` is the per-summary-bit forwarding entry; `struct zpci_aift` owns global AEN forwarding tables and locks; `kvm_s390_pci_interp_allowed()` performs machine/config capability gating.
- Dependencies: generic KVM/PCI headers plus s390 airq/cpu APIs. `kvm_s390_pci_interp_allowed()` depends on `get_cpu_id()` and multiple `sclp.has_*` capability flags.
- Integration role: defines the shared layout consumed by `pci.c` and any interrupt-forwarding path that needs to map summary bits back to `struct kvm`.
- Risks: interpretation is denied on specific machine IDs even if feature bits look present; that policy is encoded here, so changes in supported hardware require updating this switch.
- Study notes: `kvm_s390_pci_si_to_kvm()` is the fast lookup from summary-interruption bit to guest, guarded by `CONFIG_VFIO_PCI_ZDEV_KVM` and `aift->kzdev` validity.
