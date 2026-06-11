# Research: sources/bpf-next/sound/soc/codecs/sta32x.c

Source group: `group-004320-4ba96806cd2c`
Grouped report: `Docs/researches/groups/group-004320-4ba96806cd2c_research.md`

## `sources/bpf-next/sound/soc/codecs/sta32x.c`
- Purpose: large STA32x 2.1-channel digital amplifier driver with power-supply/clock/reset handling, DAI format/rate programming, many user controls, coefficient upload/readback, coefficient shadow RAM, and optional ESD watchdog recovery.
- Important symbols/config: `struct sta32x_priv`; regulator/clock/reset resources; coefficient helpers (`sta32x_coefficient_get/put`, `sta32x_sync_coef_shadow`, `sta32x_cache_sync`); watchdog path comparing cached vs uncached `CONFA`; DAI ops `set_sysclk`, `set_fmt`, `hw_params`; DT parser `sta32x_probe_dt()`.
- Dependencies/integration/risks/study notes: depends on external `sound/sta32x.h` platform data plus regulators, optional clock, optional reset GPIO, and regmap maple cache; integrates as one stereo playback DAI with 3 output widgets. Visible risk: `sta32x_probe()` dereferences `sta32x->pdata` extensively without a local null guard, so platform data / DT configuration appears mandatory in practice; coefficient/state recovery is complex and worth tracing alongside `sta32x.h` register definitions.
