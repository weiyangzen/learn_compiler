# Research: sources/bpf-next/arch/s390/kvm/Makefile

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kvm/Makefile`
- Build file for s390 KVM objects.
- Pulls in generic `virt/kvm/Makefile.kvm`, adds include paths for `virt/kvm` and `arch/s390/kvm`, and defines `kvm-y` object list.
- Core objects include `kvm-s390`, intercept/interrupt/priv/sigp/diag/gaccess/guestdbg/vsie/pv/dat/gmap/faultin`; PCI support is conditional on `CONFIG_VFIO_PCI_ZDEV_KVM`.
- Integration role: ties arch KVM implementation into the kernel build under `CONFIG_KVM`.
- Risks/study notes: object list shows subsystem boundaries; `dat.o` from this manifest is one part of a larger KVM MMU stack.
