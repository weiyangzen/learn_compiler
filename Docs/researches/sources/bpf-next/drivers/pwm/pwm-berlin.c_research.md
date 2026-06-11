# Research: sources/bpf-next/drivers/pwm/pwm-berlin.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-berlin.c`
- Purpose: Marvell Berlin four-channel PWM driver with a peculiar prescaler implementation.
- Important symbols: `berlin_pwm_config()` uses clock rate and optionally a special 4096 prescale mode; `berlin_pwm_set_polarity()`, `enable()`, `disable()` operate on per-channel register blocks; suspend/resume snapshots raw register state in `struct berlin_pwm_channel`.
- Dependencies/integration: MMIO, enabled clock, OF match `marvell,berlin-pwm`, core `.apply`.
- Risks: only the 4096 prescaler mode is considered useful because intermediate prescales are documented as effectively broken/useless; no `.get_state`, so restored/requested state may diverge from hardware if changed externally.
- Study notes: the big comment about bogus prescaler moduli is the key hardware insight.
