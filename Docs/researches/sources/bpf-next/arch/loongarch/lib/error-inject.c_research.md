# Research: sources/bpf-next/arch/loongarch/lib/error-inject.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/lib/error-inject.c`
- Purpose: arch hook for function error injection to force an immediate return from a probed function.
- Important symbols: `override_function_with_return()` sets instruction pointer to saved return address (`regs->regs[1]`); `NOKPROBE_SYMBOL` prevents recursion.
- Dependencies/integration: used by generic error-injection and kprobe infrastructure.
- Risks/study notes: assumes register 1 is the architectural return-address slot on LoongArch.
