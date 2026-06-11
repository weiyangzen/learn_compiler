# Research: sources/bpf-next/include/linux/toshiba.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/toshiba.h`
- Purpose: tiny internal wrapper for Toshiba SMM access.
- Important symbols: `tosh_smm(SMMRegisters *regs)`.
- Dependencies: UAPI `linux/toshiba.h` for `SMMRegisters`.
- Integration role: Toshiba platform driver code can issue SMM calls through a single declared entry point.
- Risks/study notes: the ABI surface is almost entirely the `SMMRegisters` struct from UAPI; correctness depends on exact register layout and calling convention, not on logic in this header.
