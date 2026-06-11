# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcvt-bad-4.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcvt-bad-4.s`
Negative rounded-conversion test for `vcvta/vcvtn/vcvtp/vcvtm`, rejecting IT use and unsupported 64-bit type pairs. It exists because rounding-mode mnemonics add another parser branch that could accidentally accept old VFP spellings.
