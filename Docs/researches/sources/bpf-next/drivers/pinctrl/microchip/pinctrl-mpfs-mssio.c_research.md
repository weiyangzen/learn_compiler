# Research: sources/bpf-next/drivers/pinctrl/microchip/pinctrl-mpfs-mssio.c

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/microchip/pinctrl-mpfs-mssio.c`
- Full Polarfire MSSIO pinctrl/pinconf driver covering pad mux, per-pin electrical config, and bank voltage selection through a second sysreg regmap.
- Important pieces: function name table `mpfs_pinctrl_function_names[]`; register translation helpers for IOMUX and IOCFG; pinconf support for bias, drive strength, Schmitt input, low-power bits, power source, and custom DT params `microchip,clamp-diode` / `microchip,ibufmd`; `PIN_CONFIG_POWER_SOURCE` maps to bank-wide voltage control registers.
- Integration role is broader than the IOMUX0 driver: it uses generic pinctrl/pinmux helpers, `syscon_regmap_lookup_by_compatible("microchip,mpfs-sysreg-scb")`, and custom pinconf params. Risks: `pinconf_set()` writes a freshly generated IOCFG value rather than merging with current state, so unspecified bits get cleared; the mutex is initialized but unused; bank-voltage changes are bank-wide even when requested per pin/group.
