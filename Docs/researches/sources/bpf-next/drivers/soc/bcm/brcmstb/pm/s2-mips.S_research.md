# Research: sources/bpf-next/drivers/soc/bcm/brcmstb/pm/s2-mips.S

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/bcm/brcmstb/pm/s2-mips.S`
- Purpose: assembly implementation of S2 standby entry/resume for BMIPS, designed to avoid stack-heavy calling conventions and to lock critical code into I-cache.
- Important symbols: `LEAF(brcm_pm_do_s2)` consumes a 6-word parameter array; it locks both itself and the warm restart vector in I-cache, issues `PM_S2_COMMAND`, waits for interrupt, polls DDR PLL lock, delays via TIMER1, then powers back up and unlocks cache lines.
- Dependencies/integration: called from `brcmstb_pm_s2()` in `pm-mips.c`; uses offsets and constants from `pm.h` plus BMIPS restart-vector symbols from architecture code.
- Risks: hardcoded 27,000-tick delay assumes a specific timer rate; all parameters are treated as `u32`, which is intentional for MIPS here but ABI-sensitive; correctness depends on cache-control opcodes and exception-vector residency.
- Study notes: the code saves/restores only selected callee-saved registers and CP0 status, relying on the surrounding C path for higher-level state.
