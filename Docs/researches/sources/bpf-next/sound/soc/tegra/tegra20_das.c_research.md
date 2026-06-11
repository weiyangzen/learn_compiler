# Research: sources/bpf-next/sound/soc/tegra/tegra20_das.c

Source group: `group-004396-0a8d135210eb`
Grouped report: `Docs/researches/groups/group-004396-0a8d135210eb_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra20_das.c`
- Purpose: Very small driver for Tegra20 DAS, the digital audio switch/crossbar used to connect DAP pins and DAC/I2S/AC97 engines.
- Key symbols/config: Register-field macros describe DAP-to-DAC and DAC-to-DAP muxing; helpers `tegra20_das_connect_dap_to_dac()` and `...connect_dac_to_dap()` simply write the mux registers; probe creates a regmap and installs a minimal default routing for DAP1/DAC1 and DAP3/DAC3.
- Integration/risks/study notes: No DAI/component/DAPM exposure is visible here; the file explicitly states the driver is “dumb” and performs no validation, so bad routes are possible if later code writes conflicting values.
