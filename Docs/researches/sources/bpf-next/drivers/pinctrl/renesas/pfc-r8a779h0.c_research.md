# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a779h0.c

Source group: `group-003052-c1ddf23d3c3f`
Grouped report: `Docs/researches/groups/group-003052-c1ddf23d3c3f_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a779h0.c`
Purpose: SoC-specific pin controller description for Renesas R-Car `r8a779h0`, supplying the `sh_pfc` core with pin identities, mux choices, register layouts, drive strength, bias, and I/O-voltage control metadata.

Important symbols/configuration:
- `CFG_FLAGS` enables drive-strength and pull-up/down support by default; some GPIO banks also add `SH_PFC_PIN_CFG_IO_VOLTAGE_18_33`.
- `CPU_ALL_GP` / `CPU_ALL_NOGP` define the full pin inventory, including three non-GPIO voltage-selector pins `VDDQ_AVB[0-2]`.
- `GPSR*`, `IP*SR*`, `MOD_SEL4_*`, `PINMUX_GPSR`, `PINMUX_IPSR`, and `PINMUX_MOD_SELS` encode the mux matrix and selection bitfields.
- `pinmux_data[]` is the authoritative function-to-register-value mapping, including plain GPSR selections and `PINMUX_IPSR_MSEL(...)` cases for I2C alternate select bits.
- Large families of `*_pins[]` / `*_mux[]` arrays define reusable groups for AVB, CAN-FD, HSCIF/SCIF, I2C, MMC, MSIOF, QSPI, PWM, SSI, TPU, etc.
- `pinmux_config_regs[]`, `pinmux_drive_regs[]`, `pinmux_bias_regs[]`, and `pinmux_ioctrl_regs[]` hardcode MMIO register addresses and per-bit layouts.
- `r8a779h0_pin_to_pocctrl()` maps a pin to the relevant POC register for voltage control; `r8a779h0_pinmux_info` exports the whole table set.

Dependencies:
- Includes Linux core headers plus local `sh_pfc.h`.
- Uses framework macros/helpers such as `RCAR_GP_PIN`, `PINMUX_CFG_REG*`, `SH_PFC_PIN_GROUP`, `SH_PFC_FUNCTION`, `rcar_pinmux_get_bias`, and `rcar_pinmux_set_bias`.

Integration role:
- This is pure data/model code for the Renesas pinctrl driver. The generic `sh_pfc` core consumes `r8a779h0_pinmux_info` to program GPSR/IPSR/MOD_SEL/drive/bias/POC registers at runtime from device-tree pinctrl states.

Risks:
- The file is heavily table-driven and mostly macro-expanded; small copy/paste mistakes can silently misroute pins or register bits.
- Many pins participate in overlapping groups (`SCIF` vs `HSCIF`, `AVB` MII vs RGMII, IRQ vs peripheral), so board DTS choices must avoid illegal combinations.
- `r8a779h0_pin_to_pocctrl()` only covers selected GPIO ranges and the three VDDQ pins; unsupported pins return `-EINVAL`, so not every pin has voltage-switch support.
- Visible comment drift exists in a few spots, which is a maintenance hazard in such a dense mapping file.

Study notes:
- Read it in layers: pin inventory/macros, mux enums/marks, `pinmux_data[]`, group arrays, then register tables.
- The key ABI-relevant content is the register address map and bitfield ordering; that is what must stay synchronized with hardware manuals.
- AVB0/1/2 are the richest examples because they exercise mux groups, drive control, bias control, and POC voltage selection together.
