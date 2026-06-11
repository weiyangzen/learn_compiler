# Research: sources/bpf-next/arch/powerpc/kvm/book3s_segment.S

Source group: `group-000830-7a5e12d9ff3d`
Grouped report: `Docs/researches/groups/group-000830-7a5e12d9ff3d_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_segment.S`
- Purpose: PR-KVM real-mode guest entry/exit implementation after the outer trampoline, including segment/SLB setup, guest register restoration, and guest state save on exit.
- Important symbols/config: `kvmppc_handler_trampoline_enter`, `kvmppc_interrupt_pr`, `kvmppc_handler_trampoline_exit`; platform-specific segment helpers come from `book3s_64_slb.S` or `book3s_32_sr.S`. Uses `USE_QUICK_LAST_INST` to fetch the trapping instruction by temporarily enabling DR.
- Dependencies/integration: operates on `SVCPU_*` shadow-vcpu fields plus PACA/HSTATE fields, restores host MSR/FSCR/HID5 on exit, and can tail back through real Linux interrupt handlers for external/decrementer/perf/doorbell cases.
- Risks: the “quick last instruction” fetch deliberately toggles MSR.DR in real mode and relies on `KVM_GUEST_MODE_SKIP` to survive nested faults. 64-bit feature-gated FSCR and HID5 handling adds more architectural state to keep synchronized.
- Study notes: this file is the actual save/restore heart of PR guest execution. Read it together with `book3s_interrupts.S` and `book3s_rmhandlers.S` to understand full control transfer.
