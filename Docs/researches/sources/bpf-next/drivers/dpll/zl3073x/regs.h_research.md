# Research: sources/bpf-next/drivers/dpll/zl3073x/regs.h

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/regs.h`
Purpose: complete register and bitfield map for the ZL3073x family, including mailbox windows and flash-mode registers. Important symbols/config: encoded register descriptor macros `ZL_REG[_IDX]`, topology limits (`ZL3073X_NUM_*`), all page/offset/size definitions, mode/state enums, and flash utility register definitions. Integration/risk: this is the binary-tooling/hardware ABI anchor for the whole driver; any mistaken offset/size/bit mask here invalidates every helper above it, so it is the highest-value file for auditing hardware correctness.
