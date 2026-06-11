# Research: sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra234.c

Source group: `group-003067-d6104c02186e`
Grouped report: `Docs/researches/groups/group-003067-d6104c02186e_research.md`

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra234.c`
- Purpose: Tegra234 pinctrl description for both the main pinmux block and the always-on (`aon`) pinmux block. Like other Tegra files, it is declarative SoC data consumed by the shared Tegra pinctrl core.
- Important symbols: two pin enums split between main and AON ranges, `tegra234_pins[]`, `tegra234_aon_pins[]`, per-pin `*_pins[]` arrays, `enum tegra_mux_dt`, `tegra234_functions[]`, layered macros `PIN_PINGROUP_ENTRY_*`, `DRV_PINGROUP_ENTRY_*`, `PINGROUP(...)`, `tegra234_groups[]`, `tegra234_aon_groups[]`, `tegra234_pinctrl`, `tegra234_pinctrl_aon`.
- Configuration model: Compared with Tegra210/30, this file exposes richer mux metadata: `sfsel_bit`, `e_io_hv_bit`, `pbias_buf_bit`, `preemp_bit`, `rfu_in_bit` placeholders, plus optional per-group drive configuration embedded by `drive_<group>` macro fragments. Some groups have no drive register entry via `DRV_PINGROUP_ENTRY_N`.
- Dependencies: Linux `property.h`, `module.h`, `mod_devicetable.h`, platform/pinctrl headers, and Tegra shared pinctrl core. Probe uses `device_get_match_data()` to select either main or AON `tegra_pinctrl_soc_data`.
- Integration role: One `platform_driver` matches both `"nvidia,tegra234-pinmux"` and `"nvidia,tegra234-pinmux-aon"`. The SoC data objects define different pin/group tables but share the same function-name table and common backend.
- Risks: This file mixes several register regions with large sparse offsets (`0x0000`, `0x15000`, `0x19000`, etc.), so bank/offset mistakes are easy. Main and AON pin enums live in separate anonymous enums, so maintenance requires care to avoid assuming one contiguous namespace. Many capabilities are encoded by numeric literal bits in macros, which makes review harder and errors subtle.
- Study notes: The biggest architectural difference from older Tegra files is the dual-domain support and macro composition for “pin entry” versus “drive entry”. Also note `sfsel_in_mux = true`, indicating GPIO/SFIO select is treated as part of mux handling in the backend.
