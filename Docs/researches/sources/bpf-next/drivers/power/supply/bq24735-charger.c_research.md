# Research: sources/bpf-next/drivers/power/supply/bq24735-charger.c

Source group: `group-003103-35ed372b273f`
Grouped report: `Docs/researches/groups/group-003103-35ed372b273f_research.md`

## `sources/bpf-next/drivers/power/supply/bq24735-charger.c`
- Purpose: minimal SMBus charger driver for BQ24735 that models the charger as a `POWER_SUPPLY_TYPE_MAINS`, supports enabling/disabling charging, and monitors adapter presence via GPIO or a charger-options status bit.
- Important symbols/config: register constants for charge current/voltage/input current and manufacturer/device IDs; `struct bq24735` keeps platform data, current charging enable policy, optional AC-detect GPIO, and polling work. DT parsing accepts `ti,charge-current`, `ti,charge-voltage`, `ti,input-current`, `ti,external-control`; optional runtime polling uses `poll-interval`.
- Dependencies: SMBus word reads/writes, power-supply core, OF helpers, optional GPIO, threaded IRQ or delayed work polling, external platform header `linux/power/bq24735-charger.h`.
- Integration role: on probe it optionally configures charge/current/voltage limits, verifies manufacturer/device IDs when AC is present, registers a power-supply, and then keeps hardware charging state aligned with the software `charging` flag when AC insert/remove events arrive via IRQ or polling.
- Risks: no battery metrics or fault reporting beyond online/status; if `ext_control` is set the driver becomes mostly observational and skips hardware programming; adapter presence check falls back to reading `CHARGE_OPT`, so transient SMBus errors look like “not present”; register values are written directly after masking, implying board code must already provide register-encoded values.
- Study notes: this file is board-policy oriented and thin. The key distinction is between the software `charging` intent and actual AC presence, coordinated in `bq24735_update()`.
