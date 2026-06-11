## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra186.c`
Purpose: static SoC description for Tegra186 pinmux/pinctrl, split into main and AON domains. The file is mostly data tables that map pin IDs, pin names, mux function names, per-pin groups, drive-strength register layouts, and device-tree compatibles into the generic Tegra pinctrl core.

Important symbols/configuration:
- Two pin ID enums define main-domain pins first, then AON-domain pins; these IDs back both `pinctrl_pin_desc` arrays and one-pin group arrays.
- `tegra186_pins[]` and `tegra186_aon_pins[]` export pin descriptors to the Linux pinctrl subsystem.
- `enum tegra_mux_dt` plus `tegra186_functions[]` define mux selector ordering; `PINGROUP(...)` entries use these enum constants positionally.
- `PIN_PINGROUP_ENTRY_Y/N` and `DRV_PINGROUP_ENTRY_Y/N` encode register presence and bitfield layout. Main groups use bank `0`; AON drive groups use bank `1`.
- `tegra186_groups[]` and `tegra186_aon_groups[]` are the core integration tables: each group binds pins, four candidate mux functions, mux/pupd/tri-state register offsets, selected control bits, and an associated drive-strength definition.
- `tegra186_pinctrl` and `tegra186_pinctrl_aon` advertise capabilities to the common driver: `schmitt_in_mux = true`, `drvtype_in_mux = true`, `sfsel_in_mux = true`, `hsm_in_mux = false`.
- Device-tree entry points are `nvidia,tegra186-pinmux` and `nvidia,tegra186-pinmux-aon`; `tegra186_pinctrl_probe()` just forwards the matched `tegra_pinctrl_soc_data` into `tegra_pinctrl_probe()`.

Dependencies/integration role:
- Depends on Linux pinctrl core headers and the Tegra shared implementation in `pinctrl-tegra.h`.
- This file does not implement pinctrl ops itself; it supplies declarative metadata consumed by the generic Tegra pinctrl driver during `platform_driver` probe and `arch_initcall` registration.

Risks:
- The visible table has at least one data-quality bug: `PINCTRL_PIN(TEGRA_PIN_GPIO_CAM5_PN4, "GPIO_CAM6_PN5")` mismatches ID and name, which can mislabel the exported pin name and confuse DT/debugging tools.
- Because mux/function wiring is entirely table-driven, enum order drift or copy/paste mistakes can silently misroute functions.
- Several groups intentionally expose no drive register (`DRV_PINGROUP_ENTRY_N`); consumers must not assume all groups support electrical tuning.
- Empty `sdmmc4_*_pins[]` groups still appear in mux tables; that is harmless only if the common core tolerates zero-pin groups.

Study notes:
- Tegra186’s layout pattern is: pin enum -> descriptor array -> one-pin arrays -> function enum/name table -> macro-compressed group tables -> `tegra_pinctrl_soc_data`.
- Useful details for later cross-file comparison are the main/AON split, bank usage, and the fact that per-group electrical capabilities vary by pin family.

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra194.c`
Purpose: Tegra194 equivalent of the Tegra186 pinctrl data file, but with a larger pin surface, explicit IO rail metadata per group, and main/AON tables covering more pad domains such as EQOS, QSPI0/1, SDMMC1/3/4, PCIe lanes, UFS, and CAN AON pins.

Important symbols/configuration:
- Two pin enums again split main and AON domains. Main-domain pins include functional pads plus special pads like `*_COMP`, `*_HV_TRIM`, and `SDMMC4_*`.
- `tegra194_pins[]` / `tegra194_aon_pins[]` define exported pins.
- `enum tegra_mux_dt` is broader than Tegra186, adding selectors such as `SLVS`, `IGPU`, `QSPI0`, `QSPI1`, `MIPI`, `DGPU`, and `SDMMC4`.
- `tegra194_functions[]` must stay in exact enum order because `PINGROUP(...)` stores raw enum constants.
- `PIN_PINGROUP_ENTRY_Y` here adds an `io_rail` parameter; every `PINGROUP(...)` instance passes a rail string such as `"vddio_audio"`, `"vddio_cam"`, `"vddio_eqos"`, or `"vddio_sys"`. That is a notable ABI/configuration input to the common Tegra core.
- `tegra194_groups[]` and `tegra194_aon_groups[]` carry the real mux/electrical map. Compared with Tegra186, many high-speed groups mark `hsm_in_mux = true` at SoC level and several pads expose HV/LPDR/pre-emphasis/reset bits.
- `DRV_PINGROUP_ENTRY_N` is used much more aggressively for some families, even when mux control exists, meaning the pad has a mux entry but no separate drive-strength register entry in this table.
- SoC descriptors `tegra194_pinctrl` / `_aon` set all core capability flags true except none are false here; notably `hsm_in_mux = true`.

Dependencies/integration role:
- Same integration model as Tegra186: pure metadata consumed by the shared Tegra pinctrl core via `tegra_pinctrl_probe()`.
- DT compatibles are `nvidia,tegra194-pinmux` and `nvidia,tegra194-pinmux-aon`; driver registration is via `arch_initcall`.

Risks:
- The amount of duplicated declarative data makes copy/paste drift a primary risk: wrong function ordering, wrong register offsets, or wrong IO rail strings would all be hard to catch at compile time.
- The presence of separate `QSPI0` and `QSPI1` muxes plus shared `QSPI_COMP` means any mismatch between per-pad mux families and compensation pad assumptions could be subtle.
- `DRV_PINGROUP_ENTRY_N` on some high-speed pads means tuning support is inconsistent across families; downstream expectations must match the table, not the pad name.
- AON system pins like `shutdown_n`, `pmu_int_n`, `soc_pwr_req`, `clk_32k_in` are safety-critical; incorrect bit metadata here would affect boot/power behavior, not just peripheral muxing.

Study notes:
- Tegra194 extends the Tegra186 schema rather than changing architecture: same macro-heavy table generation, but richer mux space and per-group `io_rail` tagging.
- The most important visible delta versus Tegra186 is that electrical domain/rail identity is encoded directly in each `PINGROUP`, which likely matters for voltage-aware validation in the shared core.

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
