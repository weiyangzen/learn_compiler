# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-amlogic-t7.c

Source group: `group-003011-5c6bd713a2a0`
Grouped report: `Docs/researches/groups/group-003011-5c6bd713a2a0_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-amlogic-t7.c`
Purpose: AXG-style pinctrl description for Amlogic T7 peripheral banks, covering a much larger multimedia-oriented pin space than C3.

Important symbols/configuration:
- `t7_periphs_pins[]`: enumerates large bank set `B/C/X/W/D/E/Z/T/M/Y/H` plus `GPIO_TEST_N`.
- The `*_pins[]` definitions expose storage, UART/I2C/SPI, HDMI RX/TX, CEC, Ethernet, TS input, ISO7816, TDM/PDM/SPDIF, PCIe clock request, display timing, mic-mute, etc.
- `t7_periphs_groups[]` maps each signal to a mux selector using `GROUP(..., func)`.
- `*_groups[]` arrays aggregate group names into logical functions for pinctrl users.
- `t7_periphs_banks[]` defines IRQ and GPIO register layout with drive-strength support via `BANK_DS`.
- `t7_periphs_pmx_banks[]` defines AXG mux register offsets.
- `t7_periphs_pinctrl_data` selects `meson_axg_pmx_ops` and `meson_a1_parse_dt_extra`.
- DT binding is `amlogic,t7-periphs-pinctrl`.

Dependencies:
- Pin IDs from `<dt-bindings/gpio/amlogic,t7-periphs-pinctrl.h>`.
- Generic Meson core plus AXG mux layer.

Integration role:
- Supplies SoC-specific metadata to `meson_pinctrl_probe`; actual programming flows through shared Meson/AXG code.

Risks:
- Very high maintenance surface: many alternate placements for the same peripheral families and many bank-local function numbers.
- Visible table anomaly: `rtc_clk_out_pins[]` is listed under “Bank E func2” but maps `GPIOD_5`; this deserves hardware-manual cross-check.
- Naming consistency matters for DT consumers; e.g. `sck`/`sda` spellings are mixed across I2C declarations and must stay aligned with function/group names, not protocol terminology.

Study notes:
- Compared with smaller SoC files, T7 shows the same schema scaled up: per-pin arrays, per-group mux selector, per-function name lists, then bank/register metadata.
- Good file to study domain breadth of Meson pinctrl descriptions.
