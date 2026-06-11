# Research: sources/binutils-gdb/gas/testsuite/gas/i386/oversized16.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/oversized16.s`
Purpose: 16-bit Intel-syntax test for instructions with oversized prefixes/displacements in 16-bit mode. Important symbols/config: `long16`, `lwpins/lwpval/bextr`, HLE-prefixed `add/sub`; integration role: checks emission/diagnostics for long encodings with mode overrides; risks/study notes: the point is encoded size/prefix stacking, not instruction semantics.
