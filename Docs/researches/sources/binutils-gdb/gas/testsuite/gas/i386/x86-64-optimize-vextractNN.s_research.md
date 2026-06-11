# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-vextractNN.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-vextractNN.s`
Purpose: coverage for `vextractf/i*` family with zero immediate. Important items: 128-bit and NNxM extracts from YMM/ZMM into XMM/YMM, high vector registers, and high base register `%r18` for memory destinations. Integration role: encoding optimization and compressed-disp behavior on extract instructions. Risks/study notes: organized by destination width, which is the right way to read it.
