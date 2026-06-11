## `sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a77470.c`

Purpose: SoC-specific pin controller description for Renesas `r8a77470`. It is almost entirely declarative: it enumerates pins, alternate functions, selector bits, pin groups, pull/bias metadata, and register layouts so the generic `sh_pfc` core can program the hardware.

Important symbols/configuration:
- `CPU_ALL_GP` / `CPU_ALL_NOGP` describe the full pin inventory, including per-pin flags like `SH_PFC_PIN_CFG_PULL_UP`, `SH_PFC_PIN_CFG_PULL_DOWN`, and `SH_PFC_PIN_CFG_IO_VOLTAGE_18_33`.
- The large `enum` defines the internal IDs for data pins, functions (`FN_*`), and exported mux marks (`*_MARK`); `pinmux_data[]` is the key translation table from GPSR/IPSR/MOD_SEL fields to those IDs.
- `pinmux_groups[]` and `pinmux_functions[]` assemble user-visible mux groups for AVB, DU, I2C0-4, MMC/SDHI, QSPI, SCIF/HSCIF-style serial blocks, USB, and VIN.
- `pinmux_config_regs[]` maps the hardware register model: `GPSR0..5`, `IPSR0..17`, and `MOD_SEL0..2`; `unlock_reg` is `0xe6060000` (`PMMR`).
- `r8a77470_pin_to_pocctrl()` is the only real logic: it maps a subset of SD/MMC-related pins to `POCCTRL` register `0xe60600b0` bit positions for voltage control.
- `pinmux_bias_regs[]` defines pull-up/pull-down mappings for `PUPR0..5`.

Dependencies:
- Core dependency is `"sh_pfc.h"` and the generic Renesas helpers `rcar_pinmux_get_bias` / `rcar_pinmux_set_bias`.
- Everything is encoded through framework macros like `PINMUX_IPSR_GPSR`, `PINMUX_IPSR_MSEL`, `SH_PFC_PIN_GROUP`, `BUS_DATA_PIN_GROUP`, and `SH_PFC_FUNCTION`.

Integration role:
- `r8a77470_pinmux_info` is the exported descriptor the common PFC driver binds to when `CONFIG_PINCTRL_PFC_R8A77470` is enabled.
- Group aliases/subsets matter operationally: e.g. `sdhi1_*` partly reuses `mmc_*` pins, so the file models both logical peripherals over overlapping physical lanes.

Risks:
- Extremely high table-coupling: enum order, `pinmux_data[]`, group arrays, and `pinmux_config_regs[]` must stay consistent or mux programming silently breaks.
- Many pins are shared across unrelated peripherals; correctness depends on matching `MOD_SEL*` values with the intended function variant.
- `r8a77470_pin_to_pocctrl()` only handles specific pin ranges; extending SD/MMC voltage domains would require updating this logic, not just tables.

Study notes:
- Read this file in layers: inventory macros -> `FN_/MARK` enum -> `pinmux_data[]` -> peripheral groups/functions -> register tables.
- The AVB/DU/VIN sections are good examples of how one physical bus is split into reusable pin groups and then exposed as higher-level functions.

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a7778.c`

Purpose: Pin-function controller description for Renesas `r8a7778`. Like the `r8a77470` file, it is a data-heavy SoC map for the generic `sh_pfc` driver, but it uses more local helper macros to reduce repetition and has several selector-driven aliases.

Important symbols/configuration:
- `CPU_ALL_GP` / `CPU_ALL_NOGP` define GPIO-backed pins plus three non-GPIO pins: `CLKOUT`, `CS0`, and `CS1_A26`.
- The master `enum` covers GPSR/IPSR function IDs plus a large `SEL_*` block used by `MOD_SEL0/1` to steer multi-route peripherals such as SCIF, SSI, VIN, SDHI, CAN, HSCIF, HSPI, FM/GPS, and I2C.
- `pinmux_data[]` is the central mux table. It contains ordinary `PINMUX_IPSR_*` entries and some special `PINMUX_DATA(...)` entries for `VI0_R*_A/B/C/D` variants, where the same IPSR slot is disambiguated by `SEL_VI0_*`.
- Local macros `SH_PFC_PINS`, `SH_PFC_MUX1/2/3/4/8`, and peripheral-specific wrappers (`SCIF_PFC_*`, `SDHI_PFC_*`, `SSI_PFC_*`, etc.) generate the concrete `*_pins[]` / `*_mux[]` tables.
- `pinmux_config_regs[]` describes `GPSR0..4`, `IPSR0..10`, and `MOD_SEL0..1`; `unlock_reg` is `0xfffc0000`.
- `pinmux_bias_regs[]` defines pull-up-capable pins via `PUPR0..5`. This file exposes no SoC-specific `pin_to_pocctrl` hook.

Dependencies:
- Uses `"sh_pfc.h"` plus generic bias helpers `rcar_pinmux_get_bias` / `rcar_pinmux_set_bias`.
- Includes `<linux/io.h>` and `<linux/pinctrl/pinconf-generic.h>`, but the visible file remains table-driven rather than performing direct register I/O.

Integration role:
- `r8a7778_pinmux_info` is the exported SoC descriptor used by the common Renesas pinctrl driver.
- It models a broad older-generation mux fabric: audio clocks, CAN, RMII Ethernet, HSCIF, HSPI, LBSC chip selects, MMC/SDHI, SSI, USB power/OVC, and VIN pipelines.

Risks:
- Selector interactions are the main maintenance hazard: many alternatives are valid only with matching `SEL_*` state, so updating a pin route requires checking both IPSR and MOD_SEL tables.
- Non-GPIO pins (`PIN_CS0`, `PIN_CS1_A26`, `PIN_CLKOUT`) are mixed with GPIO-backed pins in groups, which makes overlap bugs harder to spot.
- The special `VI0_R*` handling is subtle; comments like “see `sel_vi0`” signal that plain mark-to-pin mapping is insufficient without understanding selector state.

Study notes:
- Start with the `SEL_*` enum tail and `MOD_SEL0/1`; many later mux entries only make sense once those selectors are understood.
- The helper macros make peripheral sections readable: each block declares physical pins first, then the corresponding mux marks, then group/function registration near the end.
