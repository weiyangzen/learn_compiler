# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/dis-addr-addiw.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/dis-addr-addiw.s`
Purpose: address-annotation/disassembly test for RV64 `auipc` + `addiw` / `c.addiw` sequences, especially 32-bit sign-extension into 64-bit addresses. Important config is the set of `.set addr_*` expected addresses and `.option norvc` scoping around non-compressed cases. Dependencies are assembler location accounting and disassembler address computation; risk is wrong sign-extension or compressed-PC offset math.
