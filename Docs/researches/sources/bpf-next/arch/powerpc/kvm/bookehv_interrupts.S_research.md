# Research: sources/bpf-next/arch/powerpc/kvm/bookehv_interrupts.S

Source group: `group-000832-22cbe89061ed`
Grouped report: `Docs/researches/groups/group-000832-22cbe89061ed_research.md`

## `sources/bpf-next/arch/powerpc/kvm/bookehv_interrupts.S`
- Purpose: low-level Book E HV KVM entry/exit assembly for guest exceptions. It saves guest state into `struct kvm_vcpu`, switches back to host context, calls `kvmppc_handle_exit`, then either resumes guest or returns to `kvm_vcpu_run()`.
- Important symbols/config: `kvm_handler_common` is the shared exception-save path; `kvm_handler`/`kvm_lvl_handler` generate per-interrupt stubs; `NEED_EMU`, `NEED_DEAR`, `NEED_ESR` control extra state capture; `__kvmppc_vcpu_run` and `kvmppc_resume_host` are the main host/guest transition points. `CONFIG_64BIT`, `CONFIG_KVM_EXIT_TIMING`, and BookE HV exception SPR differences heavily shape codegen.
- Dependencies: relies on KVM/PowerPC offset macros such as `VCPU_GPR()`, `VCPU_SHARED_*`, PACA/thread offsets, MAS register SPR definitions, and the C helper `kvmppc_handle_exit`.
- Integration role: this is the ABI-critical handoff between hardware exception state and higher-level KVM exit handling. It also preserves host PID/MAS/SPRG state and reinstalls guest MAS/SPRG/MSR/PC before `rfi`.
- Risks: very sensitive to struct layout drift and SPR semantics; bugs here corrupt host or guest register state. The conditional save/restore of nonvolatile GPRs based on resume flags is performance-critical but easy to mismatch with C-side expectations.
- Study notes: trace the state flow around `VCPU_SHARED_MSR`, MAS save/restore, PID switching, and the `RESUME_FLAG_*` contract with `kvmppc_handle_exit`.
