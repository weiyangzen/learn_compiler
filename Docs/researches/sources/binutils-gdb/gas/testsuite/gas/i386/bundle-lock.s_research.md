# Research: sources/binutils-gdb/gas/testsuite/gas/i386/bundle-lock.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/bundle-lock.s`
Purpose: exhaustive positive/negative bundle-lock layout test with 32-byte bundles (`.bundle_align_mode 5`). Macros generate locked instruction sequences of sizes 1..32 at every possible offset 0..31, then add an explicit nested `.bundle_lock` case; this stresses boundary padding and lock grouping logic. Study note: the macro structure is the main artifact, not the `clc`/`cld` instructions themselves.
