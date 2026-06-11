# Research: sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra20.c

Source group: `group-003066-73c2a089f4b2`
Grouped report: `Docs/researches/groups/group-003066-73c2a089f4b2_research.md`

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra20.c`
Purpose: older Tegra20 pinctrl description with a different structure from Tegra186/194. It models GPIO-capable pins first, then non-GPIO-only pads, groups many pins into legacy mux groups, and additionally registers clock muxes derived from pinmux state.

Important symbols/configuration:
- GPIO numbering is explicit and foundational: `_GPIO(offset)` defines the first large block of pin IDs, and `NUM_GPIOS` marks the handoff to non-GPIO-only pins via `_PIN(offset)`. This ensures pin IDs align with the Tegra20 GPIO driver naming/numbering.
- `tegra20_pins[]` is a single combined descriptor array for GPIO-capable and dedicated pads.
- Many `*_pins[]` arrays describe legacy functional groups rather than mostly one-pin groups. Examples: `dap1_pins`, `sdio1_pins`, `xm2c_pins`, `drive_lcd2_pins`.
- `enum tegra_mux` and `tegra20_functions[]` define a legacy selector space with functions such as `IDE`, `GMI`, `MIPI_HS`, `SFLASH`, `TWC`, and multiple clock outputs.
- Register layout is older and more manual: `TRISTATE_REG_A`, `PIN_MUX_CTL_REG_A`, `PULLUPDOWN_REG_A`, `PINGROUP_REG_A` are used by macros to store register offsets relative to block bases.
- `MUX_PG`, `PULL_PG`, `DRV_PG_EXT`, and `DRV_PG` build `tegra20_groups[]`, which mixes three kinds of groups in one array:
  - full mux/tri-state/pull groups,
  - pull-only groups,
  - drive-strength-only groups.
- `tegra20_pinctrl` includes Tegra20-specific integration fields not seen in the newer files: `.ngpios = NUM_GPIOS` and `.gpio_compatible = "nvidia,tegra20-gpio"`. Capability flags are all false (`hsm_in_mux`, `schmitt_in_mux`, `drvtype_in_mux`).
- `tegra20_pinctrl_register_clock_muxes()` is unique in this set: it registers read-only clock muxes `cdev1_mux`, `cdev2_mux`, and `csus_mux` using parent-name tables and raw pinmux register bits from `pmx->regs[1] + 0x8`.

Dependencies/integration role:
- Depends on the shared Tegra pinctrl core plus Linux clock framework (`<linux/clk-provider.h>`), unlike the newer data-only files.
- Probe flow is `tegra_pinctrl_probe()` first, then `tegra20_pinctrl_register_clock_muxes()` to expose clock-tree state tied to pinmux selections.

Risks:
- This file relies heavily on register-base subtraction in macros; wrong base constants or offsets would silently map control bits to the wrong hardware register.
- Mixed group types in one `tegra20_groups[]` array mean any common-core assumptions about mux/pull/drive field presence must be carefully guarded.
- Pin IDs are ABI-like because they must match the GPIO driver numbering; changing enum order or `_GPIO` assignments would break integration.
- Visible pin-name typo risk exists here too: `PINCTRL_PIN(TEGRA_PIN_VI_D10_PT2, "VD_D10 PT2")` likely should be `"VI_D10 PT2"`.

Study notes:
- Tegra20 is structurally different from Tegra186/194: fewer per-pin groups, more shared legacy mux groups, explicit GPIO numbering compatibility, and integrated clock-mux registration.
- When studying the Tegra pinctrl family, this file is the best example of the older Tegra binding/core contract before the newer one-pin, banked, macro-expanded Tegra186+ style.
