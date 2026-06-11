# Research: sources/binutils-gdb/ld/testsuite/ld-arc/attr-merge-5b.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arc/attr-merge-5b.s`
Companion ARC EM attribute file with ISA config `"FPUDA,CD,BS"`. It omits the explicit multiply attribute, forcing merge logic to infer compatibility from ISA config strings. Risk/study: test is about normalization of overlapping attribute sources.
