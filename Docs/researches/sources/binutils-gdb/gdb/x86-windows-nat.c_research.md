# Research: sources/binutils-gdb/gdb/x86-windows-nat.c

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/x86-windows-nat.c`
- Purpose: Windows x86/x86-64 nat backend combining generic x86 debug-register logic with Win32 thread `CONTEXT` management.
- Important symbols: `x86_windows_per_inferior` extends `windows_per_inferior` with segment-register classification and context fill/invalidate hooks; `x86_windows_nat_target` selects WOW64 vs native mappings, updates thread contexts on continue/single-step, fetches/stores individual registers, adjusts PC after software breakpoints, and classifies software-breakpoint exceptions; `display_selectors`/`display_selector` implement `info w32 selector`.
- Dependencies/integration: uses `windows_nat` abstractions, register mapping tables from i386/amd64 tdep, generic x86 debug-register state, and `info_w32_cmdlist` from `windows-tdep`.
- Risks: debug-register updates are deferred and suppressed if `Dr6` suggests a pending watchpoint event, which avoids losing hits but makes behavior timing-sensitive; register fetch/store has several special cases for 16-bit segment-like fields and x87 FOP encoding.
- Study notes: unlike BSD/Linux backends, `windows_set_dr`/`windows_set_dr7` do not write hardware directly; they only mark all threads dirty so `thread_context_continue` can push mirrored values safely.
