# Research: sources/binutils-gdb/gas/testsuite/gas/i386/oversized64.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/oversized64.s`
Purpose: 64-bit analogue of `oversized16.s`, adding an explicit EVEX `.insn` line. Important symbols/config: `long64`, FS/GS overrides, `.insn EVEX... %xmm23 ... %xmm26`; integration role: stress test for long encodings and large prefixes in 64-bit mode; risks/study notes: raw `.insn` makes the final line especially useful for instruction-length edge cases.
