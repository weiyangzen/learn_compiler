# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-faminmax-illegal.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-faminmax-illegal.s`
- Purpose: negative test for illegal `famax` / `famin` forms.
- Important symbols/configuration: grouped bad cases for operand mismatch, disallowed types, wrong arity, spelling errors, missing qualifiers, and out-of-range register numbers.
- Dependencies: parser diagnostics for new AdvSIMD min/max instructions.
- Integration role: ensures the assembler rejects malformed syntax and illegal type combinations, not just encodes happy paths.
- Risks: exact diagnostic strings are external; this file alone does not document expected messages.
- Study notes: the structure makes it easy to map parser responsibilities by failure category.
