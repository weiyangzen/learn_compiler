# Research: sources/bpf-next/arch/loongarch/kvm/switch.S

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kvm/switch.S`
- Assembly world-switch implementation between host root mode and guest mode, plus auxiliary save/restore helpers for FP/LSX/LASX.
- `kvm_enter_guest` saves selected host GPRs into a synthetic `pt_regs` area, records host stack/thread/per-CPU state into `kvm_vcpu_arch`, stores the active `kvm_vcpu` in scratch CSR, and executes `kvm_switch_to_guest`.
- `kvm_exc_entry` is the guest-exit vector: it saves guest GPRs, snapshots guest-visible exception CSRs (`ESTAT/ERA/BADV/BADI`), restores host exception context and root page tables, calls the C exit handler, and either resumes host or re-enters guest.
- `kvm_switch_to_guest` programs `ECFG.VS`, `EENTRY`, guest `ERA`, guest page-table base, TGID state in `GTLBC`, sets `PRMD.PIE`, sets `GSTAT.PVM`, restores guest GPRs, and finishes with `ertn`.
- ABI/study notes: layout constants like `KVM_ARCH_*`, `PT_*`, and saved-register subsets must match C structures exactly; exception handling assumes the world-switch code sits in an address range safe without guest TLB translation.
