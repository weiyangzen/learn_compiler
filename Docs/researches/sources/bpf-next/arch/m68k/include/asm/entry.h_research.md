# Research: sources/bpf-next/arch/m68k/include/asm/entry.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/entry.h`
- Defines exception/syscall stack layout and the assembly/C save-restore macros used on entry/exit paths. It has separate logic for ColdFire vs classic m68k, plus a special software-USP path for older ColdFire cores lacking separate supervisor/user stack pointers.
- Integration role is central trap handling, syscall entry, and context switching. Key study points are the reserved `%a2` `current` convention on MMU kernels, the `ALLOWINT` IPL mask difference for Atari-only builds, and the way `SAVE_ALL_*` encodes whether a frame originated from a syscall (`orig_d0`) or interrupt (`-1` sentinel).
