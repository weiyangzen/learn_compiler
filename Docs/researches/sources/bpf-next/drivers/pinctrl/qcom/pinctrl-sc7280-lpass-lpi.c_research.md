# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc7280-lpass-lpi.c

Source group: `group-003030-e855f51864d9`
Grouped report: `Docs/researches/groups/group-003030-e855f51864d9_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc7280-lpass-lpi.c`
- Purpose: LPASS LPI pinctrl variant for SC7280/SM8350 audio-subsystem GPIOs, using the separate `pinctrl-lpass-lpi` framework rather than `pinctrl-msm`.
- Important symbols/configuration:
  - `enum lpass_lpi_functions` enumerates LPI mux functions for SoundWire, DMIC, I2S, quad MI2S, and GPIO.
  - `sc7280_lpi_pins` defines only 15 pins (`gpio0..gpio14`), showing this is a small audio-local pin controller.
  - `sc7280_groups[]` uses `LPI_PINGROUP(pin, slew, f1, f2, ...)`; several pins use `LPI_NO_SLEW` while others provide explicit slew indices.
  - `sc7280_functions[]` and `sc7280_lpi_data` form the variant descriptor consumed by generic `lpi_pinctrl_probe`.
  - One driver supports both `qcom,sc7280-lpass-lpi-pinctrl` and `qcom,sm8350-lpass-lpi-pinctrl`.
- Dependencies: `pinctrl-lpass-lpi.h` helpers/types and generic `lpi_pinctrl_probe` / `lpi_pinctrl_remove`.
- Integration role: supplies per-SoC LPASS pin topology to a reusable LPI pinctrl implementation, separate from the main TLMM domain.
- Risks:
  - Function selection is very positional; a change in `LPI_MUX_*` enum ordering would silently corrupt mux programming.
  - Shared data for both SC7280 and SM8350 assumes identical LPASS LPI wiring in this subset.
  - The file has no wakeirq or GPIO-bank metadata, so all behavior is delegated to the LPI framework.
- Study notes: this is structurally different from the TLMM files and is the cleanest example here of a small variant table feeding a reusable pinctrl backend.
