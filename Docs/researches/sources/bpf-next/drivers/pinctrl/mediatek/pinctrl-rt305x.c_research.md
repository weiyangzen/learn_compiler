# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-rt305x.c

Source group: `group-003010-a1f28c6d539e`
Grouped report: `Docs/researches/groups/group-003010-a1f28c6d539e_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-rt305x.c`
- Purpose: shared pinmux driver for RT305x-family parts (`rt305x`, `rt3350`, `rt3352`, `rt5350`) using the generic MTMIPS backend.
- Important symbols/configuration: multi-bit UARTF mode field (`RT305X_GPIO_MODE_UART0_MASK/SHIFT` and variants like `PCM_UARTF`, `GPIO_I2S`); SoC-specific group tables `rt3050_pinmux_data[]`, `rt3352_pinmux_data[]`, `rt5350_pinmux_data[]`; runtime SoC dispatch in `rt305x_pinctrl_probe()`.
- Dependencies: arch-specific SoC detection helpers `soc_is_rt5350()`, `soc_is_rt305x()`, `soc_is_rt3350()`, `soc_is_rt3352()`, plus the MTMIPS generic driver.
- Integration role: maps different SoC revisions onto different mux group tables while reusing the same platform driver.
- Risks: probe chooses tables by runtime SoC ID, not by compatible alone, so arch detection must stay consistent with DT. The `"uartf"` group is especially subtle because different mode values expose different subsets/pin ranges. The match table includes `"ralink,rt2880-pinmux"`, which looks broad enough to deserve scrutiny.
- Study notes: `GRP(..., mask, shift)` is used for true bitfields here, not just single-bit gates. `spi_cs1` groups demonstrate per-group alternative function values inside the same mux field.
