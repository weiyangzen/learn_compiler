# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-pextr.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-pextr.s`
Purpose: optimization coverage for `pextrd/q` and `vpextrd/q`. Important items: reg vs memory destinations, extended GPRs `%r18d/%r18`, and high XMM source `%xmm17`. Integration role: encoding selection for extract-to-GPR/memory forms. Risks/study notes: compare 32-bit and 64-bit extract behavior side by side.
