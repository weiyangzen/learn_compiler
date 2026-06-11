# Research: sources/bpf-next/arch/loongarch/kernel/stacktrace.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/stacktrace.c`
- Exposes kernel and user stack walking entry points for the architecture.
- `arch_stack_walk()` seeds an unwind from either live registers or synthesized `dummyregs`; `arch_stack_walk_reliable()` is stricter and returns `-EINVAL` on null/invalid addresses, consumer rejection, or unwind engine errors.
- User backtraces are frame-pointer based: `arch_stack_walk_user()` follows `regs->regs[22]`, and `copy_stack_frame()` safely copies a `struct stack_frame` from user memory with `pagefault_disable()` and monotonic-FP validation.
- Dependencies are the generic stacktrace API plus arch unwind helpers from `<asm/unwind.h>` and saved register accessors like `thread_saved_fp()` / `thread_saved_ra()`.
- Study note: reliability depends on the selected unwind backend; user walking does not decode instructions, it only trusts frame chain layout and alignment.
