# Research: sources/binutils-gdb/gas/testsuite/gas/i386/mpx-16bit.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/mpx-16bit.s`
Purpose: 16-bit wrapper for MPX coverage plus a small `.code32` disassembler-oriented block. Important symbols/config: `.include "mpx.s"`, `bad16` label, `.att_syntax prefix`; integration role: validates MPX parsing in 16-bit context and exposes 16-bit-addressing disassembly cases; risks/study notes: the extra `bad16` block is not just a wrapper; it explicitly targets 16-bit addressing seen by disassembly.
