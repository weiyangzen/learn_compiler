# Research: sources/bpf-next/include/linux/bcd.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bcd.h`
- Purpose: BCD↔binary conversion helpers with constant-folding fast paths.
- Important symbols: macros `bcd2bin`, `bin2bcd`, `bcd_is_valid`; compile-time forms `const_bcd2bin`, `const_bin2bcd`, `const_bcd_is_valid`; runtime functions `_bcd2bin` and `_bin2bcd`.
- Dependencies: `linux/compiler.h` for `__builtin_constant_p` and const attributes.
- Integration role: used by RTC and firmware-oriented code dealing with BCD register formats.
- Risks: conversions operate on byte-sized BCD assumptions; invalid BCD input is only detectable if the caller explicitly uses `bcd_is_valid`.
- Study notes: the design optimizes constant expressions aggressively, so many call sites compile to pure arithmetic without function calls.
