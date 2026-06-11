# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-rt2880.c

Source group: `group-003010-a1f28c6d539e`
Grouped report: `Docs/researches/groups/group-003010-a1f28c6d539e_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-rt2880.c`
- Purpose: RT2880-specific pinmux driver that declares the available mux groups and binds them to the generic MTMIPS pinctrl core.
- Important symbols/configuration: GPIO mode bits such as `RT2880_GPIO_MODE_I2C`, `..._SPI`, `..._PCI`; function arrays like `i2c_grp[]`; group table `rt2880_pinmux_data_act[]`; probe `rt2880_pinctrl_probe()`.
- Dependencies: `pinctrl-mtmips.h`, OF platform driver registration, and the MTMIPS core implementation in `pinctrl-mtmips.c`.
- Integration role: supplies the SoC-specific mux topology only. The generic MTMIPS core handles all pinctrl registration and register writes.
- Risks: entirely table-driven, so wrong `pin_first/pin_count` or wrong mode bit directly misprograms hardware. All groups here use a single-bit mux field, so any later SoC revision needing multi-bit selection would require structural changes, not just table edits.
- Study notes: the final `{ 0 }` sentinel is what the core uses to count groups. Compatibility strings include both `"ralink,rt2880-pinctrl"` and `"ralink,rt2880-pinmux"`.
