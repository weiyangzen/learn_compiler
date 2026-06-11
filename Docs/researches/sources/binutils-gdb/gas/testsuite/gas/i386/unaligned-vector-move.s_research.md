# Research: sources/binutils-gdb/gas/testsuite/gas/i386/unaligned-vector-move.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/unaligned-vector-move.s`
Checks assembler option behavior that can encode aligned-move mnemonics (`movaps/movapd/movdqa` and VEX/EVEX forms) as unaligned vector moves; role is encoding-policy regression rather than semantic instruction coverage; risk is mnemonic/encoding divergence surprising disassembly or users.
