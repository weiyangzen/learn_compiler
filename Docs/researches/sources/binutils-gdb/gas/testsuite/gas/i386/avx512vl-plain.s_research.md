# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512vl-plain.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512vl-plain.s`
Purpose: tests that plain `.arch .avx512vl` plus explicit `{evex}` prefixes interact correctly with extension-specific instructions `vaesenc`, `vgf2p8mulb`, and `vpclmulqdq`. It then switches `.arch` to `.vaes`, `.gfni`, and `.vpclmulqdq` individually, checking feature decoupling. Study note: this file is about ISA bookkeeping, not displacement or masking.
