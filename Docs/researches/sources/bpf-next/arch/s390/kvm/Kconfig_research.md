# Research: sources/bpf-next/arch/s390/kvm/Kconfig

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kvm/Kconfig`
- Kconfig entry point for s390 KVM support.
- `VIRTUALIZATION` is default-on; `KVM` defaults to built/available and selects a large set of common KVM capabilities plus s390-relevant async PF, VFIO, irqchip, and MMU aging support.
- `KVM_S390_UCONTROL` adds userspace-controlled VM mode behind `CAP_SYS_ADMIN`.
- Integration role: gates build of `arch/s390/kvm`.
- Risks/study notes: config selects indicate what common KVM subsystems s390 depends on; UCONTROL is the notable s390-specific feature knob here.
