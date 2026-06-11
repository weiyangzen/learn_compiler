# Research: sources/bpf-next/arch/x86/kernel/paravirt-spinlocks.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/paravirt-spinlocks.c`
- Purpose: isolates paravirtual spinlock glue in an ftrace-compatible TU and exposes native lock/unlock/preemption callbacks for paravirt patching.
- Important symbols/config: `virt_spin_lock_key`, `native_pv_lock_init()`, `__native_queued_spin_unlock`, `__native_vcpu_is_preempted`, `paravirt_set_cap()`, `pv_ops_lock`. `CONFIG_SMP` and `CONFIG_PARAVIRT_SPINLOCKS` gate most logic.
- Dependencies/integration: uses static keys for hypervisor detection, `PV_CALLEE_SAVE_REGS_THUNK` wrappers for ABI/calling-convention compatibility, and updates x86 feature caps (`X86_FEATURE_PVUNLOCK`, `X86_FEATURE_VCPUPREEMPT`) based on whether pv ops remain native.
- Risks: correctness depends on function pointer identity comparisons against thunk symbols, so thunk generation and call ABI are part of the contract.
- Study notes: this file is mostly about paravirt patchability and symbol shape, not lock algorithm implementation.
