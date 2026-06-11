# Research: sources/binutils-gdb/gas/testsuite/gas/i386/inval-avx512f.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/inval-avx512f.s`
Purpose: extensive negative AVX-512F testcase covering bad masking, broadcasting, gather/scatter addressing, decorator placement, tuple/broadcast mismatches, and illegal `{sae}` usage. Important symbols/config: `.allow_index_reg`, repeated syntax switches, many mask/decorator combinations; integration role: high-value semantic validator for EVEX operand/decorator rules; risks/study notes: the file is large because AVX-512 legality depends on many orthogonal fields, so decorator position and memory tuple semantics are the main study axes.
