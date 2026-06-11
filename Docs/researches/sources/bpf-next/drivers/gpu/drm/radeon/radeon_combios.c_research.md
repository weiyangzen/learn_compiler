# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_combios.c

Source group: `group-001788-df463c3424f9`
Grouped report: `Docs/researches/groups/group-001788-df463c3424f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_combios.c`
Purpose: legacy Radeon COMBIOS parser and executor. It reads BIOS tables, derives display/I2C/clock/power metadata, builds legacy connector topology, runs ASIC init scripts, and updates BIOS scratch registers used for firmware-driver coordination.

Important symbols/configuration:
- `enum radeon_combios_table_offset`, `enum radeon_combios_ddc`, `enum radeon_combios_connector`: table IDs and legacy connector/DDC encodings.
- `combios_get_table_offset()`: core table resolver; mixes absolute header offsets with relative offsets chained through other tables.
- Hardcoded EDID path: `radeon_combios_check_hardcoded_edid()`, `radeon_bios_get_hardcoded_edid()`.
- I2C setup: `combios_setup_i2c_bus()`, `radeon_combios_get_i2c_info_from_table()`, `radeon_combios_i2c_init()`.
- Display metadata extraction: `radeon_combios_get_clock_info()`, `radeon_combios_get_tv_info()`, `radeon_combios_get_lvds_info()`, TMDS helpers, DAC helpers.
- Connector construction: `radeon_get_legacy_connector_info_from_table()`, `radeon_get_legacy_connector_info_from_bios()`, plus many board-specific quirks.
- Power/thermal path: `radeon_combios_get_power_modes()` parses overdrive/powerplay tables and may instantiate I2C thermal devices.
- BIOS script execution: `combios_parse_mmio_table()`, `combios_parse_pll_table()`, `combios_parse_ram_reset_table()`, `radeon_combios_asic_init()`.

Dependencies:
- Heavy reliance on Radeon BIOS/register macros: `RBIOS*`, `RREG*`, `WREG*`, PLL/MMIO register definitions, `CHIP_*` family checks.
- DRM EDID helpers, DRM mode helpers, Radeon I2C/encoder/connector helpers, Linux I2C client creation.
- Optional PPC platform probing under `CONFIG_PPC_PMAC` / `CONFIG_PPC64`.

Integration role:
- Supplies the non-ATOM display path with connector inventory, panel timings, TMDS/LVDS/DAC tuning, and BIOS-owned scratch state.
- Also programs early hardware state from BIOS command tables before normal KMS operation.

Risks:
- BIOS table parsing is pointer/offset heavy and mostly trust-based; malformed VBIOS data can misroute execution.
- Family-specific DDC remapping and board-ID quirks are fragile and hard to audit.
- ASIC init interprets BIOS opcodes into direct MMIO/PLL writes, so bad offsets or wrong family assumptions are high impact.
- Power-state allocation has partial failure paths and only very limited power-state coverage.

Study notes:
- Read this as three layers: table lookup, data extraction, then side effects.
- The biggest integration seams are `radeon_add_legacy_connector()`, `radeon_add_legacy_encoder()`, `radeon_i2c_create()/lookup()`, and scratch-register writers.
- The connector-table fallback logic matters: explicit BIOS connector info, then DFP/CRT heuristics, then platform tables.
