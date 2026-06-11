# Research: sources/bpf-next/arch/arm64/kvm/fpsimd.c

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/fpsimd.c`
- Purpose: host/guest FPSIMD/SVE state ownership handoff around guest entry/exit on the host side.
- Important symbols/config:
  `kvm_arch_vcpu_load_fp()`, `kvm_arch_vcpu_ctxflush_fp()`, `kvm_arch_vcpu_ctxsync_fp()`, `kvm_arch_vcpu_put_fp()`.
  Uses `host_data_ptr(fp_owner)`, `guest_owns_fp_regs()`, `fpsimd_save_and_flush_cpu_state()`, `fpsimd_bind_state_to_cpu()`, `TIF_FOREIGN_FPSTATE`.
- Dependencies/integration:
  cooperates with hyp-side lazy FP trap handling in `hyp/include/hyp/switch.h`; host side just prepares metadata and ensures host state is flushed/unbound before guest use.
  SVE state comes from `vcpu->arch.sve_state`; SME guests are explicitly unsupported.
- Risks:
  correctness depends on strict IRQ/preemption context rules; `ctxsync` requires IRQs disabled.
  mismatched ownership bookkeeping would corrupt host or guest FP state, especially across kernel NEON use or SVE-enabled guests.
- Study notes:
  file is intentionally small because the real register switching is trap-driven at EL2; this layer mainly maintains ownership invariants.
