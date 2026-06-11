# Research: sources/bpf-next/arch/microblaze/kernel/unwind.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/unwind.c`
Instruction-scanning stack unwinder for MicroBlaze, built around finding `addik r1, r1, -FRAME_SIZE` prologues and stepping caller frames without frame pointers. Key symbols are `find_frame_creation()`, `lookup_prev_stack_frame()`, `microblaze_unwind_inner()`, and `microblaze_unwind()`; it depends on trap metadata from `entry.S`, `_switch_to`, and task/cpu-context layouts. Biggest study note: `unwind_trap()` is a stub, so unwinding through trap frames is intentionally incomplete.
