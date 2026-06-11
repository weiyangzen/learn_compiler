# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm6115-lpass-lpi.c

Source group: `group-003032-76ebea2cb16c`
Grouped report: `Docs/researches/groups/group-003032-76ebea2cb16c_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm6115-lpass-lpi.c`
- Purpose: SM6115 LPASS LPI variant, smaller and simpler than the SM4250 version; it focuses on audio/data interfaces across only 19 pins.
- Important symbols/configuration: `sm6115_lpi_pins`, `sm6115_groups`, `sm6115_functions`, and `sm6115_lpi_data` are the only real payload; functions are limited to `dmic*`, `i2s*`, `qua_mi2s*`, `swr_*`, `wsa_mclk`, plus GPIO.
- Dependencies/integration: same `pinctrl-lpass-lpi.h` and `lpi_pinctrl_probe`/`lpi_pinctrl_remove` integration pattern as SM4250; OF compatible is `qcom,sm6115-lpass-lpi-pinctrl`.
- Risks: many pins are dual-purpose between SoundWire and MI2S/I2S, so mux conflicts are inherent; unlike the TLMM drivers there is no wakeirq or tile metadata, so all behavior is in the pin/function/group tables.
- Study notes: this is a good minimal reference for the LPASS LPI model; compare it with SM4250 to separate generic LPI structure from SoC-specific audio routing differences.
