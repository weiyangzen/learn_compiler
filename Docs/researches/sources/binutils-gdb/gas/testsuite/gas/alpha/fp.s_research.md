# Research: sources/binutils-gdb/gas/testsuite/gas/alpha/fp.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/alpha/fp.s`
Purpose: Alpha floating-constant directive encoding test. Important symbols/config: `.t_floating`, `.d_floating`, `.g_floating`, `.s_floating`, `.f_floating` with commented expected byte patterns. Dependencies: target-specific floating literal encoders and endian layout. Integration role: regression test for non-IEEE/VAX-style Alpha data pseudo-ops. Risks/study: comments are the only expected encoding oracle; last `.long` padding helps objdump alignment.
