# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval.s`
Purpose: catch a wide range of x86-64 illegal instructions and address/operand forms. Important items: banned legacy opcodes (`aaa`, `daa`, `into`, `pusha`), invalid far/control-transfer size forms, illegal 16-bit addressing, bad RIP/EIP/SIB combinations, out-of-range displacement, bad Intel syntax memory sizes, and oddballs like `movnti %ax`. Integration role: broad “mode legality” regression corpus. Risks/study notes: this is a high-value survey file for understanding what x86-64 explicitly forbids even when similar 16/32-bit encodings exist.
