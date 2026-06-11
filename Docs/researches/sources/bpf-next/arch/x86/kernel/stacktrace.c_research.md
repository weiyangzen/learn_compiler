# Research: sources/bpf-next/arch/x86/kernel/stacktrace.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/stacktrace.c`
- Purpose: kernel and user stack walking for x86, including a “reliable” kernel walk variant and simple user frame-pointer traversal.
- Important symbols/config: `arch_stack_walk()`, `arch_stack_walk_reliable()`, `arch_stack_walk_user()`, `copy_stack_frame()`.
- Dependencies: unwind API (`unwind_start()`, `unwind_next_frame()`), `pt_regs`, user access checks, frame-pointer based user ABI.
- Integration role: backend for generic stacktrace/debugging facilities and reliability-sensitive callers.
- Risks/study notes: reliable walking rejects user-mode terminal regs, kernel interrupt frames under frame pointers, unwind errors, and unknown/generated text; user walking is intentionally conservative and depends on userspace frame-pointer chaining.
