# Research: sources/bpf-next/lib/bcd.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/bcd.c`
- Purpose: tiny helpers converting between packed BCD and binary.
- Important symbols: `_bcd2bin()` and `_bin2bcd()`; both exported.
- Dependencies/config: only depends on `linux/bcd.h` and export machinery.
- Integration role: utility for RTC and low-level firmware/device code using BCD registers.
- Risks: no range checking in `_bin2bcd()`; correctness assumes caller only passes decimal values representable in packed BCD.
- Study notes: `_bin2bcd()` uses multiplication by 103 and shift as a cheap divide-by-10 approximation.
