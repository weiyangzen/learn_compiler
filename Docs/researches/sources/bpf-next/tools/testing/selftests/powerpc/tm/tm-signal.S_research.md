# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal.S

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal.S`
Purpose: assembly helper `tm_signal_self_context_load()` that loads chosen GPR/FPU/VMX/VSX values into checkpointed and speculative contexts, then sends `SIGUSR1` from a suspended transaction. Dependencies: `basic_asm.h`, `gpr_asm.h`, `fpu_asm.h`, `vmx_asm.h`, `vsx_asm.h`. Integration role: foundation for the TM signal-context-check tests, precisely crafting the two-context state the kernel should expose. Risks/study notes: comments accurately warn that signals may not always be sent because the transaction can abort before `tsuspend.`; the helper uses pointer arithmetic to split input arrays into first/second halves.
