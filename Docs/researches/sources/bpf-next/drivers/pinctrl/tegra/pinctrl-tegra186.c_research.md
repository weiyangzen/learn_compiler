# Research: sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra186.c

Source group: `group-003066-73c2a089f4b2`
Grouped report: `Docs/researches/groups/group-003066-73c2a089f4b2_research.md`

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
