# Research: sources/binutils-gdb/gas/testsuite/gas/i386/xop.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/xop.s`
32-bit XOP corpus analogous to `x86-64-xop.s`, covering the same families but with 32-bit addressing and a smaller register set. `_start` anchors a large generated-looking matrix of AT&T-syntax forms; integration is with XOP instruction tables plus 32-bit addressing/operand parsing. Study note: comparing this with the 64-bit variant is useful for spotting which cases are architecture-width sensitive versus purely mnemonic.
