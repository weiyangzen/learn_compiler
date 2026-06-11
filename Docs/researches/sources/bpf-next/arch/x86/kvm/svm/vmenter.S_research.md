# Research: sources/bpf-next/arch/x86/kvm/svm/vmenter.S

Source group: `group-000940-000111e57ea0`
Grouped report: `Docs/researches/groups/group-000940-000111e57ea0_research.md`

## `sources/bpf-next/arch/x86/kvm/svm/vmenter.S`
- Purpose: assembly fast path for entering and leaving SVM guest mode. It performs the actual `VMRUN`/`VMLOAD`/`VMSAVE` transitions for normal guests and a separate SEV-ES variant.
- Important symbols/macros: `__svm_vcpu_run`, `__svm_sev_es_vcpu_run`, `RESTORE_GUEST_SPEC_CTRL`, `RESTORE_HOST_SPEC_CTRL`, and `SVM_CLEAR_CPU_BUFFERS`. The code also uses return-stack stuffing (`FILL_RETURN_BUFFER`) and `UNTRAIN_RET_VM` mitigations immediately after VM-Exit.
- Normal path (`__svm_vcpu_run`) saves host callee state, restores guest `SPEC_CTRL` when needed, `vmload`s host/guest-save context through `vmcb01`, loads guest GPRs from `vcpu->arch.regs`, executes `vmrun`, saves guest GPRs back on exit, restores host save area via `vmload`, then restores host speculation state and scrubs registers.
- SEV-ES path (`__svm_sev_es_vcpu_run`) is different because guest register state is encrypted/protected; it saves needed host registers to the host save area, does less explicit guest GPR shuffling, and relies on SEV-ES save-area semantics.
- Dependencies: generated offset headers (`kvm-asm-offsets.h`, `asm-offsets.h`), per-CPU `svm_data`, x86 feature alternatives, `virt_rebooting`, and `MSR_IA32_SPEC_CTRL` conventions shared with the C run loop.
- Risks: ordering is critical. The code explicitly avoids returns/indirect branches around SPEC_CTRL restoration, restores per-CPU access via `vmload`, stuffs the RSB before returning, and zeroes guest-derived registers to reduce speculative use. Any offset drift or control-flow reordering would be security- and correctness-sensitive.
- Study notes: pair this with `svm_vcpu_enter_exit()` and `svm_vcpu_run()` in `svm.c`; the C code prepares policy/state, while this file is the minimal architectural transition core.
