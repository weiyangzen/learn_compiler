# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8450-lpass-lpi.c

Source group: `group-003033-0c62206a8e42`
Grouped report: `Docs/researches/groups/group-003033-0c62206a8e42_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8450-lpass-lpi.c`
- Purpose: SM8450 LPASS LPI pinctrl driver. It extends the LPASS-LPI pattern to a larger audio pin bank with more DMIC/I2S channels, dual WSA SoundWire paths, slimbus, and external master clock options.
- Important symbols/config: `sm8450_lpi_pins[]` defines 23 audio GPIOs. `sm8450_groups[]` uses `LPI_PINGROUP()` with explicit register offsets or `LPI_NO_SLEW`. New function families include `dmic4_*`, `i2s3_*`, `i2s4_*`, `wsa2_swr_*`, `slimbus_*`, and `ext_mclk1_[a-e]`.
- Dependencies: `pinctrl-lpass-lpi.h` and the shared LPASS-LPI probe/remove helpers, plus standard Linux platform/module/gpio headers.
- Integration role: matches `qcom,sm8450-lpass-lpi-pinctrl`; like the SM8250 LPASS file, the real driver logic is generic and SoC differences are passed through `sm8450_lpi_data`.
- Risks: this bank is even more multiplexed than SM8250 LPASS. Several pins simultaneously host SoundWire, I2S, quad-MI2S, slimbus, or external clock roles, so board-level function selection must be exact. The scattered `ext_mclk1_*` variants are easy to miss because they are not grouped on adjacent pads.
- Study notes: compare it with `pinctrl-sm8250-lpass-lpi.c` to see the evolution of the LPASS-LPI schema; the shared architecture is the same, but SM8450 adds more channels and more “clock export” alternatives.
