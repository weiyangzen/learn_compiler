# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/t12_bit.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/t12_bit.s`
Focused H8/300SX bit-operation test for `bset/bclr/bnot/btst`, boolean-bit load/store ops (`bor`, `band`, `bld`, `bst`, etc.), conditional variants (`/eq`, `/ne`, `z` forms), and field ops `bfld`/`bfst`. `_start` is the only symbol, and the inline opcode comments make this both parser and encoder coverage for bit-immediate, bit-register, and absolute-memory forms; the main risk is narrow address-mode coverage compared with the arithmetic files.
