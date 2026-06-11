# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/arch-cpu-1.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/arch-cpu-1.s`
Purpose: tests interaction of `.arch` feature toggles with `.cpu` selection. Important symbols/config: `.arch isaa,no-div,emac`, `.cpu 5329`, then `mac.w ... %acc0`. Dependencies/integration: validates feature negotiation and acceptance of an EMAC instruction after CPU/arch directives. Risks/study notes: directive precedence is the real subject.
