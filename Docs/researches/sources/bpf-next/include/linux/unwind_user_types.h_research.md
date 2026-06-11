# Research: sources/bpf-next/include/linux/unwind_user_types.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/unwind_user_types.h`
Purpose: common data types for user unwinding. Important symbols are priority-ordered unwind type enums (`UNWIND_USER_TYPE_FP`), `struct unwind_stacktrace`, `struct unwind_user_frame`, and `struct unwind_user_state` tracking registers, active unwind type, available mechanisms, and completion flags. Integration role is shared state exchange between generic unwind orchestration and arch-specific walkers. Study note: the explicit bitset/priority design suggests extensibility to more unwind methods beyond frame pointers.
