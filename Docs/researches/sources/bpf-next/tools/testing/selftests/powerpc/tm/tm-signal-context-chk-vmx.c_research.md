# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal-context-chk-vmx.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal-context-chk-vmx.c`
Purpose: TM signal-frame validation for non-volatile VMX regs `vr20-vr31`. It compares `ucontext_t` vector-register save areas in both the primary and linked contexts against two halves of `vms[]`. Dependencies: `memcmp`, `altivec.h`, and `tm_signal_self_context_load()`. Integration role: validates the VMX portion of TM-aware signal save/restore ABI. Risks/study notes: debugging requires understanding that VMX save area hangs off `uc_mcontext.v_regs`.
