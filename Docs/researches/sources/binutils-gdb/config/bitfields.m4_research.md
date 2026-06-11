# Research: sources/binutils-gdb/config/bitfields.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/bitfields.m4`
Purpose: determine whether bitfield base type affects structure alignment.

Important symbols/configuration: `gt_BITFIELD_TYPE_MATTERS`; defines `HAVE_BITFIELD_TYPE_MATTERS`. Dependencies: compile-time `sizeof` comparison between two structs. Integration role: allows source to compensate for ABI/layout differences. Risks/study notes: this is ABI-relevant and host-compiler-dependent; no runtime probe needed.
