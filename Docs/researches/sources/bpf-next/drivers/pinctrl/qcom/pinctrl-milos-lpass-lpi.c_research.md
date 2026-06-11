# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-milos-lpass-lpi.c

Source group: `group-003027-74ce58da5754`
Grouped report: `Docs/researches/groups/group-003027-74ce58da5754_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-milos-lpass-lpi.c`
- Variant description for the Milos LPASS LPI pinctrl block, not the main TLMM. It models a small 23-pin audio-focused GPIO domain for DMIC, I2S, SoundWire, Slimbus, and external master clocks.
- Main symbols are `enum lpass_lpi_functions`, `milos_lpi_pins[]`, `milos_groups[]`, and `milos_functions[]`. `LPI_PINGROUP()` entries define per-pin function options and slew metadata; several pins use `LPI_NO_SLEW`.
- The file depends on `pinctrl-lpass-lpi.h` and its generic `lpi_pinctrl_probe()` / `lpi_pinctrl_remove()`. Integration is via `.data = &milos_lpi_data` in the OF match table for `"qcom,milos-lpass-lpi-pinctrl"`.
- A notable implementation detail is the comment that `gpio15` through `gpio18` “do not really exist”, yet dummy groups are still present to preserve numbering. That implies the generic LPASS-LPI layer must tolerate logical slots with no meaningful hardware use.
- Risks are overlap-heavy mux assignments and numbering assumptions. Study note: this file is structurally similar to TLMM data files, but the backend contract is different and much narrower.
