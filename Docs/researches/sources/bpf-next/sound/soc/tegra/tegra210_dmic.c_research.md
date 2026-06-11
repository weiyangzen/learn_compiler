# Research: sources/bpf-next/sound/soc/tegra/tegra210_dmic.c

Source group: `group-004397-58ca02e8eedd`
Grouped report: `Docs/researches/groups/group-004397-58ca02e8eedd_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_dmic.c`
- Purpose: ASoC capture driver for the Tegra210 digital microphone interface. It manages the DMIC clock, channel/OSR/polarity settings, optional gain boost, and CIF formatting for capture into AHUB.
- Important symbols/config: `tegra210_dmic_hw_params()` derives DMIC clock as `OSR * sample_rate`, programs `TEGRA210_DMIC_CTRL`, writes LP-filter gain, maps ALSA sample format to CIF audio bits, and sets mono/stereo conversion fields. Mixer controls expose boost gain, channel select, mono/stereo conversion, OSR, and LR polarity.
- Dependencies/integration: Uses the DMIC clock (`clk_dmic`), `regmap`, ASoC DAPM/controls, and `tegra_set_cif()` from `tegra_cif.h`. The DAI pair separates the CIF-facing endpoint from the DAP-facing endpoint; only the DAP DAI implements `hw_params`.
- Risks: `client_bits` is hardcoded to 24-bit in `hw_params()` even when the ALSA format is 16 or 32 bits, so this driver intentionally relies on CIF conversion rather than simple passthrough. There is no SoC variant handling here; only `"nvidia,tegra210-dmic"` is matched in this file.
- Study notes: The reg_defaults preconfigure the LP path as pass-through and use the LP gain register for boost, so “Boost Gain Volume” is really a coefficient write into the filter chain rather than a separate mixer block.
