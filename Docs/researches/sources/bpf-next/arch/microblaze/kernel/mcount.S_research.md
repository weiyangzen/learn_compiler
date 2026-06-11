# Research: sources/bpf-next/arch/microblaze/kernel/mcount.S

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/mcount.S`
Assembly-side ftrace engine: `_mcount`, `ftrace_caller`, `ftrace_call`, optional graph-tracing branch sites, and `return_to_handler`. It depends on exact instruction patch points used by `ftrace.c`; the hard-coded save frame and specific nop/jump placeholders make this very sensitive to any calling-sequence change.
