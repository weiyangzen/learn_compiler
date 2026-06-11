# Research: sources/bpf-next/tools/perf/trace/beauty/arch/x86/include/uapi/asm/prctl.h

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/arch/x86/include/uapi/asm/prctl.h`
Purpose: x86 `arch_prctl` constant definitions used to stringify syscall arguments. Important symbols are the `ARCH_*` request codes plus shadow-stack and xcomp-related constants; integration role is as canonical numeric input for generated lookup arrays. Risk is kernel drift: new `ARCH_*` codes require regenerating or extending perf’s beautifier tables.
