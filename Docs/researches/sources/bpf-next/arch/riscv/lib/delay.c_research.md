# Research: sources/bpf-next/arch/riscv/lib/delay.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/lib/delay.c`
- Purpose and integration: spin-based delay primitives `__delay`, `udelay`, and `ndelay` derived from cycle counters and calibrated loop constants.
- Key symbols/config/deps/risks: `UDELAY_MULT`/`NDELAY_MULT` encode integer approximations of timebase math, with a slower large-delay fallback for `udelay()`. Study the assumptions called out in comments (`HZ` bounds, overflow reasoning) because these constants are architecture calibration policy.
