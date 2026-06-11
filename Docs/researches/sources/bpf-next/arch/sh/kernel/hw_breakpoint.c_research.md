# Research: sources/bpf-next/arch/sh/kernel/hw_breakpoint.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/hw_breakpoint.c`
- Purpose: perf/ptrace-facing hardware breakpoint support for the SH UBC; manages per-CPU slot assignment, attr translation, alignment validation, exception dispatch, and one-shot ptrace semantics.
- Integration: central object is `struct sh_ubc *sh_ubc`, registered later by SoC code through `register_sh_ubc()`; trap notifications route through `hw_breakpoint_exceptions_notify()`. Risk/study: the dummy `ubc_dummy` makes early calls safe but inert, and slot count/clock lifecycle are entirely delegated to the UBC backend.
