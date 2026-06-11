# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8250-lpass-lpi.c

Source group: `group-003033-0c62206a8e42`
Grouped report: `Docs/researches/groups/group-003033-0c62206a8e42_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8250-lpass-lpi.c`
- Purpose: SM8250 LPASS LPI pinctrl driver for the low-power audio island, separate from TLMM. It models a small audio-focused GPIO block with SoundWire, DMIC, and I2S muxing.
- Important symbols/config: `enum lpass_lpi_functions`, `sm8250_lpi_pins[]`, `sm8250_groups[]`, and `sm8250_functions[]`. `LPI_PINGROUP()` encodes per-pin register/slew metadata; several groups use `LPI_NO_SLEW`, indicating fixed or unsupported slew control on those pads.
- Dependencies: `pinctrl-lpass-lpi.h` provides the LPASS-specific data structures, macros, and the shared `lpi_pinctrl_probe()` / `lpi_pinctrl_remove()` entry points. Linux GPIO/platform/module headers provide the driver shell.
- Integration role: matches `qcom,sm8250-lpass-lpi-pinctrl`; the `of_match` table passes `sm8250_lpi_data` through `.data`, so the generic LPASS-LPI core can reuse the same probe logic across SoCs.
- Risks: the bank is tiny and highly multiplexed, so functional conflicts are common by design: the same pins are reused for SoundWire, quad MI2S, DMIC, and I2S. Because everything is table-driven, wrong offset or function-slot ordering in one `LPI_PINGROUP` silently changes runtime mux behavior.
- Study notes: this file is much narrower than TLMM drivers; the key abstraction is “audio signal routing,” not general-purpose GPIO coverage.
