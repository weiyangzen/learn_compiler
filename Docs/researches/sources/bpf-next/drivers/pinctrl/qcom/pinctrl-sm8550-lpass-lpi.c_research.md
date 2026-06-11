# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8550-lpass-lpi.c

Source group: `group-003034-883995f4ef4e`
Grouped report: `Docs/researches/groups/group-003034-883995f4ef4e_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8550-lpass-lpi.c`
- Purpose: LPASS LPI pinctrl variant for `qcom,sm8550-lpass-lpi-pinctrl`, describing a much smaller audio-focused GPIO block rather than the main TLMM.
- Important symbols: `enum lpass_lpi_functions`, `sm8550_lpi_pins` for GPIO `0..22`, `sm8550_groups` built with `LPI_PINGROUP`, and `sm8550_functions` built with `LPI_FUNCTION`.
- Configuration/data model: groups encode per-pin slew configuration in the second `LPI_PINGROUP` argument, with several pins using `LPI_NO_SLEW`; muxing centers on DMIC, I2S, Slimbus, SoundWire (`swr_*`, `wsa_*`) and external master clock options.
- Dependencies: depends on `pinctrl-lpass-lpi.h` for `struct lpi_pingroup`, `struct lpi_function`, probe/remove helpers, and LPI-specific macros; standard platform driver boilerplate only wraps the variant data.
- Integration role: `lpi_pinctrl_probe` consumes `sm8550_lpi_data` from the OF match table; the file contributes only static variant metadata, not custom runtime logic.
- Risks: heavy pin sharing means many functions compete for the same small pin set, so DT mistakes can silently create impossible mux combinations; no wakeirq or special GPIO interrupt mapping is described here because that is delegated to the common LPI layer.
- Study notes: compare this file with other `*-lpass-lpi.c` variants, not TLMM files; the main differences tend to be function inventory, pin-to-group membership, and optional per-variant flags.
