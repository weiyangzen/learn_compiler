# Research: sources/bpf-next/kernel/unwind/user.c

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/unwind/user.c`
- Purpose: generic user-stack unwinder front-end, currently using frame-pointer-based unwinding when supported.
- Important symbols: `unwind_user()` loops frames into `struct unwind_stacktrace`; `unwind_user_start()` seeds IP/SP/FP/word size from pt_regs; `unwind_user_next_fp()` and `unwind_user_next_common()` implement frame advancement.
- Dependencies/config: depends on arch macros/helpers such as `ARCH_INIT_USER_FP_FRAME`, `frame_pointer(regs)`, `unwind_user_word_size(regs)`, and optional `CONFIG_COMPAT` for 32-bit word access.
- Integration role: supplies the actual faultable unwind engine used directly or via deferred unwinding.
- Risks: only frame-pointer unwinding is visible here, so coverage depends on compiler/arch support; bad user stack alignment or corrupted FP chains end unwinding quickly with `-EINVAL`.
- Study notes: the design is extensible via `available_types` bitmask, but only `UNWIND_USER_TYPE_FP` is implemented in this file.
