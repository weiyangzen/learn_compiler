# Research: sources/bpf-next/arch/loongarch/kernel/unwind.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/unwind.c`
- Provides the generic “guess” unwinder primitive `default_next_frame()`.
- It linearly scans words on the current stack segment, treating any kernel text address as a potential return PC after passing through `unwind_graph_addr()` for ftrace graph adjustments.
- If a stack segment ends, it jumps to `info->next_sp` and repeats while `get_stack_info()` can classify the next segment.
- Dependencies are minimal: `struct unwind_state`, stack metadata, and `__kernel_text_address()`.
- Study note: this is heuristic rather than reliable; it is used directly by the guess backend and as fallback by the prologue unwinder.
