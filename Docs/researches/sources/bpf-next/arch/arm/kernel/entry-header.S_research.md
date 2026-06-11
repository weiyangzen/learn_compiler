# Research: sources/bpf-next/arch/arm/kernel/entry-header.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/entry-header.S`
Purpose: macro layer shared by entry assembly files. Important symbols/config: bad-abort codes, `S_OFF`, stack/register save/restore macros, v7M exception helpers, `svc_exit`, `restore_user_regs`, context-tracking hooks, syscall invocation helper, and VMAP-stack overflow detection. Dependencies/integration: foundational contract for `entry-armv.S`, `entry-common.S`, and `entry-v7m.S`; uses `asm-offsets.h` and thread-info layout. Risks/study: this is the reusable machinery behind all exception handling, so layout changes ripple everywhere.
