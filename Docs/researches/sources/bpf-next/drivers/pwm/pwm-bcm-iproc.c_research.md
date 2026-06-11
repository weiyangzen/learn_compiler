# Research: sources/bpf-next/drivers/pwm/pwm-bcm-iproc.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-bcm-iproc.c`
- Purpose: Broadcom iProc four-channel PWM controller driver with explicit prescaler, period, and duty registers per channel.
- Important symbols: `iproc_pwmc_apply()` searches prescaler values to fit requested period/duty into 16-bit counters; `iproc_pwmc_enable()`/`disable()` enforce documented 400 ns delays; `get_state()` reconstructs timing from clock rate and prescaler.
- Dependencies/integration: MMIO, enabled clock, OF match `brcm,iproc-pwm`, standard `.apply`/`.get_state`.
- Risks: apply disables the channel before rewriting, so updates are not glitch-free; no explicit validation that duty <= period beyond arithmetic fit; period too small or too large yields `-EINVAL`.
- Study notes: polarity is supported and stored in the common control register, unlike several simpler drivers in this subset.
