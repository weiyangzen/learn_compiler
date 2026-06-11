# Research: sources/bpf-next/drivers/power/supply/bq27xxx_battery.c

Source group: `group-003104-a096db48d8bb`
Grouped report: `Docs/researches/groups/group-003104-a096db48d8bb_research.md`

## `sources/bpf-next/drivers/power/supply/bq27xxx_battery.c`
- Purpose: common core for many TI BQ27xxx fuel gauges, abstracting chip register maps, property sets, data-memory programming, caching, polling, and PM behavior behind transport-specific bus callbacks.
- Important symbols/config: `enum bq27xxx_reg_index` and the large per-chip `*_regs[]` tables define register layouts; per-chip `*_props[]` arrays define exported power-supply properties; `bq27xxx_chip_data[]` bundles register map, option bits, unseal key, data-memory definitions, and property list for each chip type.
- Data-memory support: `struct bq27xxx_dm_reg`, `bq27xxx_dm_buf`, and helpers implement guarded read/modify/write of battery data memory such as design capacity, design energy, and terminate voltage, with optional `CFGUPDATE`/soft-reset sequencing.
- Dependencies/integration: expects `struct bq27xxx_device_info` and bus ops from `<linux/power/bq27xxx_battery.h>`; exports `bq27xxx_battery_setup()`, `bq27xxx_battery_update()`, `bq27xxx_battery_teardown()`, and PM ops for transport drivers.
- Risks/study notes: many DM tables are explicitly `NULL` or “not yet tested”, so runtime configurability is intentionally partial; the code warns if `energy_full_design_uwh` differs from `charge_full_design_uah`, which is dimensionally suspicious and may be noisy; comments explicitly warn that verifying DM checksum after write can corrupt some chips; property freshness depends on cached polling plus opportunistic refresh inside `get_property()`.
