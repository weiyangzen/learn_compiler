# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-19-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-19-invalid.s`
Negative file for `svdot`/`uvdot`, rejecting wrong target widths, wrong tuple shapes, invalid `vgx` modifiers, malformed tuple lengths, and bad lane indices for both halfword and byte source families. The split between `.h`-source and `.b`-source blocks shows the assembler must distinguish multiple encodings under the same mnemonic family. Good study case for width-dependent grouped syntax.
