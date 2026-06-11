# Research: sources/binutils-gdb/config/bootstrap-lto-noplugin.mk

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/bootstrap-lto-noplugin.mk`
Purpose: enable fat-object LTO bootstrap on hosts without linker plugin support.

Important symbols/configuration: stage flags include `-flto=jobserver -frandom-seed=1`, plus `-ffat-lto-objects` for stage2/3, `do-compare=/bin/true`. Dependencies: compiler LTO support without linker plugin. Integration role: fallback bootstrap LTO mode. Risks/study notes: deterministic seed is important for compare avoidance; fat objects increase size.
