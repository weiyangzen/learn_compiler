# Research: sources/bpf-next/arch/sparc/lib/copy_user.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/copy_user.S`
Classic SPARC `__copy_user` implementation with dense exception/fixup machinery and explicit `__copy_user_begin`/`__copy_user_end` markers. Important macros are `EX`, `LD`, `ST`, and the various `MOVE_*CHUNK` helpers for aligned, halfword, and short copies; the function has optimized aligned paths and slower mismatch-alignment fallbacks. Integration role is the user-copy core for this ABI; risks are extensive fixup complexity and strong dependence on exact label layout.
