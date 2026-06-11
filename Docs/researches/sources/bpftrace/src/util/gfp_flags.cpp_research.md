# Research: sources/bpftrace/src/util/gfp_flags.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/gfp_flags.cpp`
Formats Linux GFP allocation flag bitmasks into human-readable symbolic strings using an ordered compound-flag table plus hex fallback for unknown bits. Depends on the constants declared in `gfp_flags.h`. Integration role: user-facing formatting for kernel memory-allocation flags. Risk: correctness depends on keeping compound-flag order aligned with kernel `mmflags.h`.
