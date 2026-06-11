# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-jmpabs-inval.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-jmpabs-inval.s`
Byte-level negative tests for `jmpabs` encodings using forbidden legacy prefixes and bad REX2 bit patterns; role is validating that this new control-transfer format is tightly constrained; risk is fallback acceptance as plain `mov`-like opcodes.
