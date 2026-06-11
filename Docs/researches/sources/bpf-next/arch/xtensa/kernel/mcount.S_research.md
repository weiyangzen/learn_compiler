# Research: sources/bpf-next/arch/xtensa/kernel/mcount.S

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/kernel/mcount.S`
Purpose: ftrace `mcount` trampoline. Key symbols: `_mcount`, `ftrace_stub`, ABI-specific caller/callee address reconstruction. Integration role: function tracing hooks land here before calling `ftrace_trace_function`. Risks/study notes: windowed vs call0 ABI handling is different; preserving argument registers is mandatory in call0 mode.
