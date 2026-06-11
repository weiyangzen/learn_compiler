# Research: sources/bpf-next/drivers/clk/starfive/clk-starfive-jh71x0.c

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh71x0.c`
- Purpose: generic StarFive JH71x0 clock primitive implementation used by multiple SoC/domain drivers.
- Important symbols/configuration: per-register clock state lives in `struct jh71x0_clk`; ops implement gate/div/fractional-div/mux/mux+div/inverter combinations; `starfive_jh71x0_clk_ops()` selects the correct `clk_ops` from encoded `max` bits; `jh71x0_clk_get()` is the common provider callback.
- Dependencies/integration: relies on the register encoding contract defined in `clk-starfive-jh71x0.h`; all JH7100/JH7110 table-driven drivers use this file as their execution engine.
- Risks/study notes: register writes are protected by one per-controller `rmw_lock`, which avoids torn updates but serializes all set_rate/set_parent/enable operations; rate determination logic intentionally clamps to min/max, so reviewers should check callers that depend on exact requested rates.
