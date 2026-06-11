# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm4250-lpass-lpi.c

Source group: `group-003032-76ebea2cb16c`
Grouped report: `Docs/researches/groups/group-003032-76ebea2cb16c_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm4250-lpass-lpi.c`
- Purpose: LPASS LPI pinctrl variant for SM4250 audio/low-power I/O, not a TLMM block; it describes a small 27-pin audio-centric pinmux space.
- Important symbols/configuration: the key tables are `sm4250_lpi_pins`, `sm4250_groups`, `sm4250_functions`, and `sm4250_lpi_data`; `LPI_PINGROUP(...)` rows bind each pin index to a register offset/slew capability plus up to four muxes; `LPI_NO_SLEW` marks pins without programmable slew.
- Dependencies/integration: depends on `pinctrl-lpass-lpi.h` instead of `pinctrl-msm.h`, and integrates through generic `lpi_pinctrl_probe`/`lpi_pinctrl_remove`; OF match data selects `sm4250_lpi_data` for `qcom,sm4250-lpass-lpi-pinctrl`.
- Risks: the LPASS file is sparse rather than index-dense, so some pin IDs appear in `sm4250_lpi_pins` without a matching `LPI_PINGROUP` entry in the visible table; shared audio pins have several competing functions (`dmic`, `i2s`, `swr`, `ext_mclk`, `sync_out`), so board DT selections matter.
- Study notes: compared with TLMM drivers, this file is easier to read because it omits wakeirq maps and general-purpose GPIO metadata; focus on function overlap around pins `6..18` for digital audio routing and `19..26` for QUP/sync_out use.
