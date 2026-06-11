# Research: sources/binutils-gdb/gdb/nat/x86-dregs.c

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/nat/x86-dregs.c`
Purpose: architecture-generic x86 hardware breakpoint/watchpoint manager built on a low-level function vector. Important symbols: low-level accessors around `x86_dr_low`; DR7 field macros; `x86_insert_aligned_watchpoint`, `x86_remove_aligned_watchpoint`, `x86_handle_nonaligned_watchpoint`, `x86_update_inferior_debug_regs`; exported APIs `x86_dr_insert_watchpoint`, `x86_dr_remove_watchpoint`, `x86_dr_region_ok_for_watchpoint`, `x86_dr_stopped_*`. Integration: higher native backends provide the actual DR register access, while this file owns splitting, refcounting, and trap interpretation. Risks/study notes: `hw_read` watchpoints are explicitly unsupported; unaligned regions may consume multiple DR slots; mirror state represents intended configuration, so stopped-address detection intentionally re-reads live thread registers to avoid stale-thread races.
