# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-axg-pmx.c

Source group: `group-003011-5c6bd713a2a0`
Grouped report: `Docs/researches/groups/group-003011-5c6bd713a2a0_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-axg-pmx.c`
Purpose: Generic AXG-generation pinmux backend. It translates a selected group/function into register writes for SoCs that use 4-bit-per-pin continuous mux fields.

Important symbols/configuration:
- `meson_axg_pmx_get_bank()`: finds the mux bank containing a pin from `pc->data->pmx_data`.
- `meson_pmx_calc_reg_and_offset()`: converts pin index within a bank into register number and bit offset; each pin consumes 4 bits.
- `meson_axg_pmx_update_function()`: writes a 4-bit mux value through `regmap_update_bits()` to `pc->reg_mux`.
- `meson_axg_pmx_set_mux()`: pinctrl callback; extracts `struct meson_pmx_axg_data` from `group->data` and programs every pin in the group.
- `meson_axg_pmx_request_gpio()`: forces mux value `0` for GPIO mode.
- `meson_axg_pmx_ops`: exported `pinmux_ops` used by A1/AXG/G12A/C3/T7-style drivers.

Dependencies:
- Linux pinctrl core, `regmap`, and Meson shared structures from `pinctrl-meson.h` / `pinctrl-meson-axg-pmx.h`.
- Requires SoC descriptors to populate `pmx_data`, groups, and `reg_mux`.

Integration role:
- Shared implementation layer beneath the SoC table files in this subset. Their `GROUP(..., func)` macros feed the `func` value consumed here.

Risks:
- Assumes all AXG-family SoCs use the same 4-bit packed mux encoding and that bank `reg`/`offset` metadata is correct.
- `group->data` is cast directly to `struct meson_pmx_axg_data *`; malformed group definitions would fail silently or corrupt mux programming.
- No validation that `func` fits beyond masking to `0xf`; descriptor mistakes truncate rather than error.

Study notes:
- This is the key runtime file for understanding the AXG descriptor files: almost everything else is static data for these callbacks.
- GPIO mode is just mux selector `0`.
