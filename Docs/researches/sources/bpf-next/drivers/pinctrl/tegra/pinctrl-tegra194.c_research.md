# Research: sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra194.c

Source group: `group-003066-73c2a089f4b2`
Grouped report: `Docs/researches/groups/group-003066-73c2a089f4b2_research.md`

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
