# Research: sources/bpf-next/arch/x86/um/bugs_32.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/bugs_32.c`
Purpose: early host capability probe for `cmov` and SIGILL diagnosis during UML boot. Important symbols: `host_has_cmov`, `arch_check_bugs()`, `arch_examine_signal()`. Dependencies: signals, `setjmp`/`longjmp`, register accessors, init PID heuristic. Integration role: converts host CPU mismatch into actionable UML boot diagnostics. Risks/study notes: uses runtime execution of `cmov` as detection; signal-path diagnosis only targets init SIGILL.
