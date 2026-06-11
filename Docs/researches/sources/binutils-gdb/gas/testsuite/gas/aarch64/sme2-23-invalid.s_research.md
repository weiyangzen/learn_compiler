# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-23-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-23-invalid.s`
Negative file for pair/quad conversion group ops such as `fcvtzs`, rejecting null operands, wrong source/destination widths, bad destination tuple forms, and misaligned register pairs. It confirms that the assembler enforces the specific pairwise mapping between a tuple source and a matching destination pair/quad. Useful study note: invalid examples clarify directionality.
