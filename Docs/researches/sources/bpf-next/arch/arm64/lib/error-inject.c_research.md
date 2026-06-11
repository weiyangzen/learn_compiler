# Research: sources/bpf-next/arch/arm64/lib/error-inject.c

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/error-inject.c`
Single helper `override_function_with_return()` for function error injection via kprobes. It rewrites the interrupted PC to the saved LR so the probed function returns immediately; integration is with Linux error-injection and kprobe infrastructure. Risk is low but semantics are architecture-specific register manipulation.
