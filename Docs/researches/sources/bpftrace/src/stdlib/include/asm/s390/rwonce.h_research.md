# Research: sources/bpftrace/src/stdlib/include/asm/s390/rwonce.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/s390/rwonce.h`
Purpose: same Linux-style compiler-only read/write-once helpers for s390. Important symbols/dependencies/integration: identical macro/function set as other `rwonce.h` copies, with sanitizer-aware helpers. Risks/study notes: same non-atomicity and alignment caveats apply; the comment referencing arm64 LTO is inherited generic text rather than s390-specific behavior.
