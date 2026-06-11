# Research: sources/bpf-next/tools/perf/arch/x86/util/unwind-libunwind.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/unwind-libunwind.c`
- Purpose: maps libunwind register numbers to perf’s x86 register IDs for stack unwinding support.
- Important symbols/configuration: `LIBUNWIND__ARCH_REG_ID()` with separate x86_64 and x86-32 switch tables.
- Dependencies/integration/risks: compile-time gated by `HAVE_ARCH_X86_64_SUPPORT` and non-remote libunwind build path; invalid register IDs are hard errors and logged.
