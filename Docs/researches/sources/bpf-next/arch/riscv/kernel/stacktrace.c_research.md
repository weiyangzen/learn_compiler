# Research: sources/bpf-next/arch/riscv/kernel/stacktrace.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/stacktrace.c`
Implements kernel and user stack walking. There are two unwind strategies: frame-pointer-based walking under `CONFIG_FRAME_POINTER`, and a looser stack scan otherwise.

Key exported pieces are `walk_stackframe()`, `dump_backtrace()`, `show_stack()`, `__get_wchan()`, `arch_stack_walk()`, and `arch_stack_walk_user()`. The frame-pointer unwinder validates `fp` with `fp_is_valid()`, reads saved `fp`/`ra` pairs from `struct stackframe`, adjusts ftrace graph return addresses, and recognizes exception-return frames via the `handle_exception` / `ret_from_exception_end` range. User unwinding uses `unwind_user_frame()` with `access_ok()` and inatomic copy.

Integration role is for oops reporting, scheduler wait-channel lookup, `return_address()`, and generic stacktrace consumers. Risks are unwind fragility without frame pointers and the special-case exception-frame logic.
