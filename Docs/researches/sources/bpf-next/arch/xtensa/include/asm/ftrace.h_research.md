# Research: sources/bpf-next/arch/xtensa/include/asm/ftrace.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/ftrace.h`
Purpose: Xtensa ftrace hooks and constants.
Key pieces: `ftrace_return_address()` uses `return_address`; if `CONFIG_FUNCTION_TRACER`, `_mcount` is the tracing entry and `MCOUNT_INSN_SIZE` is 3.
Integration/risk/study: instruction size matters for patching/instrumentation tooling.
