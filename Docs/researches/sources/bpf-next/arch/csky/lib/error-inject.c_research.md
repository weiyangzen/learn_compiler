# Research: sources/bpf-next/arch/csky/lib/error-inject.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/lib/error-inject.c`
Implements `override_function_with_return()` for function error injection by forcing `pc = lr`. Marked `NOKPROBE_SYMBOL`, so probes avoid instrumenting it. Integration is generic error-injection framework.
