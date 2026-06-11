# Research: sources/bpf-next/sound/soc/codecs/arizona.c

Source group: `group-004272-dd89cbd746c0`
Grouped report: `Docs/researches/groups/group-004272-dd89cbd746c0_research.md`

## `sources/bpf-next/sound/soc/codecs/arizona.c`
- Purpose: shared ASoC support for Wolfson/Cirrus “Arizona” codecs. It centralizes speaker/thermal handling, DAPM event policy, GPIO/mono/common pdata init, DAI clocking and format setup, DVFS, FLL programming, control enums/TLVs, EQ coefficient validation, and DT audio-property parsing.
- Important symbols/config: `arizona_init_*()` helpers wire codec instances to shared behaviors; `arizona_dai_ops`/`arizona_simple_dai_ops` expose startup/format/TDM/sysclk/hw_params hooks; `arizona_dvfs_*()` tracks request bits (`ARIZONA_DVFS_SR1_RQ` etc.); `arizona_set_sysclk()` and `arizona_set_fll*()` implement clock tree/FLL configuration; large exported tables (`arizona_mixer_texts/values`, sample-rate enums, ANC/LHPF/ISRC enums) define user-visible mixer routing and controls.
- Dependencies/integration: tightly coupled to `struct arizona` from MFD core, `regmap`, Linux clocks/regulators/PM runtime, and ASoC DAPM/DAI APIs. Other codec drivers can reuse this file through the exported symbols declared in `arizona.h`.
- Risks: several init helpers ignore `regmap_update_bits()` return values; `arizona_init_spk_irqs()` logs IRQ request failures but always returns `0`; many state machines rely on pending counters/delays (`in_pending`, `out_up_pending`, `out_down_pending`) and async regmap writes, so sequencing bugs would be subtle; `arizona_eq_coeff_put()` rejects unstable filters defensively, but DSP/profile data still needs to match the register layout exactly.
- Study notes: key areas to follow are `arizona_hw_params()` for BCLK/LRCLK/frame calculation, `arizona_set_fmt()` for DAI policy, `arizona_enable_fll()` for live reconfiguration/lock polling, and `arizona_of_get_audio_pdata()` for what DT properties actually influence runtime behavior.
