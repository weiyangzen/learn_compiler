# Research: sources/binutils-gdb/sim/testsuite/bfin/se_bug_ui3.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_bug_ui3.S`
Purpose: 32-bit analogue of the UI tests, using paired `.dw` values to construct 15 raw 32-bit encodings. The crucial difference is `XHANDLE` only accepts EXCAUSE `0x21`, advances `RETX` by 4, and `CHECKREG(r5, 15)` asserts all 15 illegal instructions trapped and were skipped. Dependencies mirror the other UI tests; study note is that the emitted instruction stream is little-endian halfword pairs, so any manual decoding needs to reconstruct full 32-bit words before comparing against ISA docs.
