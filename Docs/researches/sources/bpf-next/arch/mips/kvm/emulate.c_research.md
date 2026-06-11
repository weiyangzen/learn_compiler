# Research: sources/bpf-next/arch/mips/kvm/emulate.c

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kvm/emulate.c`
- Purpose: instruction/exception emulation helpers for KVM/MIPS, especially branch EPC computation, guest `CP0_Count/Compare` virtualization, WAIT handling, and MMIO load/store emulation.
- Important symbols/config: `kvm_compute_return_epc()`, `update_pc()`, `kvm_get_badinstr*()`, the large family of count/compare helpers, `kvm_mips_emul_wait()`, `kvm_mips_emulate_store()`, `kvm_mips_emulate_load()`, `kvm_mips_complete_mmio_load()`. Supports partial-word/dword merge ops and some Loongson extended loads/stores.
- Dependencies/integration: uses guest register/coprocessor state in `vcpu->arch`, hrtimers for guest timer interrupts, `kvm_mips_callbacks` for GPA translation and interrupt queueing, and KVM MMIO bus APIs.
- Risks/study notes: timer code is subtle and tries to avoid lost interrupts, drift, and discontinuities under disable/enable/frequency changes. MMIO partial-load/store merge cases are easy to regress; resume-PC handling for branch-delay faults is another high-risk area.
