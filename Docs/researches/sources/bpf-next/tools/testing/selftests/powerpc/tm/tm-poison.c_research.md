# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-poison.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-poison.c`
Purpose: checks for FP/VMX register poisoning leakage between processes on the same CPU. The child continually writes a poison value into `f31` and `vr31`; the parent pins to the same CPU and repeatedly opens/aborts transactions while verifying those registers remain at value 1. Dependencies: CPU affinity helpers via `pick_online_cpu()`, TM instructions, and `mtvsrd`/`mfvsrd` register access. Integration role: regression test for context-switch/register-save isolation bugs around TM. Risks/study notes: long runtime and affinity dependence make environment important; the timeout is encoded using TB math in inline asm, so reading comments is essential to follow liveness.
