# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-mpx-inval-2.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-mpx-inval-2.s`
Purpose: broad negative coverage for MPX instruction addressing and operand constraints. Important items: 32-bit bases, RIP/EIP forms, illegal reg operands for `bndcl/bndcu/bndcn`, malformed `bndstx/bndldx`, bad `rsp` indexing, and mirrored Intel syntax. Integration role: operand/address validator for MPX. Risks/study notes: dense file; grouping by instruction family makes it easier to read.
