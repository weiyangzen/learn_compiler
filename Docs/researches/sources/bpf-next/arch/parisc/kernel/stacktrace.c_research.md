# Research: sources/bpf-next/arch/parisc/kernel/stacktrace.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/stacktrace.c`
- Purpose/integration: Thin arch wrapper exposing stack walking to the generic stacktrace APIs using the PA-RISC unwinder.
- Key symbols/deps/risks/study notes: `walk_stackframe()`, `arch_stack_walk()`, and `arch_stack_walk_reliable()` depend entirely on `asm/unwind.h` and `__kernel_text_address()`. The “reliable” variant unconditionally returns success after using the same unwinder, so reliability is only as strong as the underlying unwind metadata/path.
