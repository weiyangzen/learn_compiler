# Research: sources/bpf-next/sound/soc/codecs/lochnagar-sc.c

Source group: `group-004289-3d241dafed5a`
Grouped report: `Docs/researches/groups/group-004289-3d241dafed5a_research.md`

## `sources/bpf-next/sound/soc/codecs/lochnagar-sc.c`
- Purpose: simple ASoC platform sound-card-style component for Cirrus Lochnagar, exposing one line DAI and two USB DAIs with basic DAPM routes.
- Important symbols/configuration: `lochnagar_sc_priv` stores only `mclk`; `lochnagar_sc_chan_constraint` limits the line interface to 4 or 8 channels; `lochnagar_sc_rate_constraint` plus `lochnagar_sc_hw_rule_rate()` constrain rates based on frame width and a 24.576 MHz budget; `lochnagar_sc_check_fmt()` accepts only I2S + normal polarity, with line requiring `CBC_CFC` and USB requiring `CBP_CFP`.
- Dependencies/integration: uses ALSA SoC, common clock framework, and platform/OF matching (`"cirrus,lochnagar2-soundcard"`); registers DAIs via `devm_snd_soc_register_component`.
- Risks/quirks visible here: `lochnagar_sc_line_startup()` enables `mclk` before later startup/constraint calls, and if one of those fails the function returns without disabling the clock; the driver relies on runtime constraints instead of encoding the exact supported rates in `rates`, so behavior depends on startup callbacks running.
- Study notes: the file is intentionally small. Read it as constraint enforcement plus clock gating around the line DAI, not as a full machine driver.
