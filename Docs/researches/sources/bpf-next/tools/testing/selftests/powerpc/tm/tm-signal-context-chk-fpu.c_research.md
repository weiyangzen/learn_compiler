# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal-context-chk-fpu.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal-context-chk-fpu.c`
Purpose: validates signal frame layout for TM-delivered signals, specifically that first context holds checkpointed FPRs and `uc_link` points to speculative FPRs. Important symbols: `fps[]` split into checkpoint/speculative halves, `signal_usr1()`, and external assembly helper `tm_signal_self_context_load()`. Integration role: one quadrant of a family checking GPR/FPU/VMX/VSX signal-frame semantics for TM. Risks/study notes: checks only non-volatile `f14-f31`, reflecting ABI expectations rather than full register coverage.
