# Research: sources/binutils-gdb/gas/testsuite/gas/gnu-attributes/oav2-interleaved-subsections.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/gnu-attributes/oav2-interleaved-subsections.s`
Purpose: positive test that attributes can be emitted while switching back and forth among multiple GNU attribute subsections. Symbols/config: subsections `gnu_abi`, `gnu_feature_and_bits`, and `foo_1`; repeated `.gnu_attribute` writes after subsection switches. Dependencies/integration: validates subsection state tracking and attribute routing. Risks/study: same keys recur across subsections intentionally; per-subsection isolation is the main point.
