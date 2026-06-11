# Research: sources/bpf-next/include/linux/unwind_user.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/unwind_user.h`
Purpose: front door for architecture-assisted user stack unwinding. Important symbols are fallback macros `ARCH_INIT_USER_FP_FRAME`, `ARCH_INIT_USER_FP_ENTRY_FRAME`, default `unwind_user_at_function_start()`, and `unwind_user()` itself. Dependencies are `unwind_user_types.h` plus `asm/unwind_user.h`, so arch code supplies most real behavior. Integration role is the generic/arch seam for frame-pointer or other user-unwind strategies. Risk: if an architecture does not provide hooks, behavior defaults to conservative no-op helpers.
