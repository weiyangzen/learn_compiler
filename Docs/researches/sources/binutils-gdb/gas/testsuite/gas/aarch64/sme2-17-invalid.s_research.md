# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-17-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-17-invalid.s`
Compact negative file for `sudot`, rejecting null operands and wrong element-width families (`.h`-based or tuple-tuple forms). It documents that `sudot` here is expected only in the byte-source grouped syntax seen in the positive file. Integration-wise it protects mnemonic specialization from over-accepting `sdot`-style forms.
