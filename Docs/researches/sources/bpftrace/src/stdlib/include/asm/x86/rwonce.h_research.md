# Research: sources/bpftrace/src/stdlib/include/asm/x86/rwonce.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/x86/rwonce.h`
Purpose: x86 copy of Linux single-access anti-optimization helpers. Important symbols/dependencies/integration: same `READ_ONCE`/`WRITE_ONCE` family and sanitizer-aware helper functions as other arch copies; used anywhere access tearing/shape matters more than full ordering. Risks/study notes: still only a compiler barrier, not a universal hardware memory-order primitive.
