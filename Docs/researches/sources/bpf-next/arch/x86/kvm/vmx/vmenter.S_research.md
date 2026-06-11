# Research: sources/bpf-next/arch/x86/kvm/vmx/vmenter.S

Source group: `group-000943-746cf84549c4`
Grouped report: `Docs/researches/groups/group-000943-746cf84549c4_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/vmenter.S`
- Purpose: assembly fastpath for entering/exiting VMX guest mode, plus IRQ/NMI-off event trampolines and a VMREAD error trampoline.
- Important symbols: `__vmx_vcpu_run`; `VMX_DO_EVENT_IRQOFF` macro; exit label `vmx_vmexit`; `vmx_do_nmi_irqoff`, `vmx_do_interrupt_irqoff`; `vmread_error_trampoline`.
- Dependencies/config: consumes `run_flags.h` bits, `kvm-asm-offsets.h` register offsets, x86 speculation-mitigation alternatives (`SPEC_CTRL`, `VERW`, `FILL_RETURN_BUFFER`, branch history clear), and host helper calls like `vmx_update_host_rsp` / `vmx_spec_ctrl_restore_host`.
- Integration role: lowest-level transition code between host and VMX guest. It loads guest GPRs, executes `VMLAUNCH`/`VMRESUME`, saves guest state on VM-exit, and performs post-exit mitigation/cleanup before returning to C.
- Risks: extremely ABI-sensitive. Stack layout, pushed arguments, and run-flag tests must match C callers exactly; speculation mitigations and “no returns before vmentry” comments are security-critical; VM-fail and fault fixups differ from normal VM-exit.
- Study notes: follow the stack frame carefully. The code saves `@vmx`, `@flags`, and `@regs`, calls `vmx_update_host_rsp`, maybe rewrites `SPEC_CTRL`, loads guest GPRs, does vmentry, then on `vmx_vmexit` stores guest GPRs back and restores host mitigations/state.
