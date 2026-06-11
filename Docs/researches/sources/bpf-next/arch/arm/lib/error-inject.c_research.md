# Research: sources/bpf-next/arch/arm/lib/error-inject.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/error-inject.c`
Implements `override_function_with_return()` for function error injection by rewriting the trapped PC to `ARM_lr`. It is marked `NOKPROBE_SYMBOL`; integration is with kernel fault/error-injection infrastructure.
