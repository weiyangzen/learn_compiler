# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vstld-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vstld-bad.s`
Very large reject-list for interleaved load/store `vld2/vld4/vst2/vst4` and part-select forms `vld20..vld43/vst20..vst43`, covering bad register lists, wrong list lengths/order, illegal bases/writeback, unsupported sizes, and predication misuse. This is a critical grammar-hardening file for some of the most complex MVE memory syntax.
