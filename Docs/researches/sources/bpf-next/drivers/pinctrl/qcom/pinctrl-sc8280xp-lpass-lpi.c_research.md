# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc8280xp-lpass-lpi.c

Source group: `group-003031-9eb9f9282a4f`
Grouped report: `Docs/researches/groups/group-003031-9eb9f9282a4f_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc8280xp-lpass-lpi.c`
- Purpose: LPASS LPI pinctrl driver for SC8280XP audio/low-power pins rather than the main TLMM block.
- Important symbols/config:
  - `enum lpass_lpi_functions` defines SoundWire, DMIC, I2S, WSA, quad MI2S, and external MCLK muxes.
  - `sc8280xp_lpi_pins[]` exposes 19 GPIO-style LPASS pins.
  - `sc8280xp_groups[]` uses `LPI_PINGROUP(...)` to encode per-pin mux options and a per-group numeric parameter; several pins use `LPI_NO_SLEW`.
  - `sc8280xp_lpi_data` packages pins/groups/functions for the common LPI probe path.
- Dependencies: built on `pinctrl-lpass-lpi.h`, `lpi_pinctrl_probe`, and `lpi_pinctrl_remove`.
- Integration role: supplies the static mux database for LPASS clients using `"qcom,sc8280xp-lpass-lpi-pinctrl"`; the common LPI framework handles registration.
- Risks:
  - Heavy mux overlap on a small pin set, especially between SoundWire, MI2S, and external MCLK signals.
  - No wakeirq/ACPI path here; this is a DT-only description layer.
  - Meaning of the numeric `LPI_PINGROUP` parameter depends on the shared header/core, so changes there could silently alter semantics.
- Study notes: compare pin reuse around `gpio0-5`, `gpio10-18`, and check `LPI_NO_SLEW` handling in the common LPI implementation.
