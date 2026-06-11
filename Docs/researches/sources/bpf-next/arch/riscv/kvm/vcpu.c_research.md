# Research: sources/bpf-next/arch/riscv/kvm/vcpu.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu.c`
- Purpose: core VCPU lifecycle and run loop for RISC-V KVM, covering creation/reset/destruction, interrupt bookkeeping, CSR/context load/save, request processing, and guest entry/exit orchestration.
- Important symbols: per-CPU `kvm_former_vcpu` enables a CSR/HGATP restore fast path; `kvm_vcpu_stats_desc` exposes VCPU stats; `kvm_riscv_reset_vcpu()` centralizes full architectural reset.
- Lifecycle: `kvm_arch_vcpu_create()` initializes ISA/config, vector/FP/timer/PMU/AIA/SBI subsystems and then resets; destroy path unwinds in the reverse direction.
- Interrupt model: `kvm_riscv_vcpu_set_interrupt()/unset_interrupt()` update `irqs_pending` plus a mask used by `kvm_riscv_vcpu_flush_interrupts()`; `kvm_riscv_vcpu_sync_interrupts()` reads back guest-modified interrupt state from hardware CSRs.
- Context switching: `kvm_arch_vcpu_load()` programs config CSRs, guest CSRs, HGATP, AIA, timer, FP, and vector state; `kvm_arch_vcpu_put()` saves them back, using NACL CSR shmem when available.
- Run loop: `kvm_arch_vcpu_ioctl_run()` handles user-return completions, request processing, VMID updates, AIA updates, guest-entry checks, tracepoints, timed guest execution, exit sync, and trap dispatch to `kvm_riscv_vcpu_exit()`.
- Dependencies: almost every visible subsystem: MMU, AIA, NACL, timer, FP/vector, PMU, SBI, tracepoints, and TLB helpers.
- Risks/study notes: guest entry path carefully sequences `SRCU`, interrupts, `vcpu->mode`, and request rechecks; the CSR fast path depends on `csr_dirty` being set by all state-mutating ioctls.
