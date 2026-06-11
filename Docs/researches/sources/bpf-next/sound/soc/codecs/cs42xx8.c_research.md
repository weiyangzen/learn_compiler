# Research: sources/bpf-next/sound/soc/codecs/cs42xx8.c

Source group: `group-004279-b914c17cda48`
Grouped report: `Docs/researches/groups/group-004279-b914c17cda48_research.md`

## `sources/bpf-next/sound/soc/codecs/cs42xx8.c`
- Purpose: Shared ASoC codec core for CS42448 and CS42888. It implements controls, DAPM, DAI ops, clock/rate validation, runtime PM, regulator/reset management, and shared component registration.
- Important symbols: `struct cs42xx8_priv`, `cs42xx8_ratios[]`, `cs42xx8_dai_ops`, `cs42xx8_driver`, exported `cs42xx8_regmap_config`, exported per-chip descriptors `cs42448_data` / `cs42888_data`, and the shared entrypoint `cs42xx8_probe()`.
- Dependencies: ASoC core/DAPM, regulators, clocks, GPIO reset, regmap, runtime PM, and macros/types from `cs42xx8.h`.
- Integration role: This is the real implementation behind both CS42448 and CS42888. The I2C wrapper just provides transport and match data; this file handles everything from chip-ID validation to runtime suspend/resume.
- Risks: `cs42xx8_dai` is a mutable static global that is modified in `cs42xx8_probe()` (`name` and `capture.channels_max`), so multiple instances or mixed chip variants share one DAI template and can interfere with each other. `cs42xx8_probe()` registers the component and then immediately sets the regmap to cache-only and disables regulators before returning, which means correct operation depends on runtime-PM resume sequencing. TDM is accepted only in slave mode and ADC quad-speed TDM is explicitly rejected.
- Study notes: The rate logic is worth studying: it validates both playback and capture ratios against one MCLK bucket so the codec can support simultaneous directions consistently. This file also shows how a shared codec core can add model-specific controls/widgets at component probe time based on `num_adcs`.
