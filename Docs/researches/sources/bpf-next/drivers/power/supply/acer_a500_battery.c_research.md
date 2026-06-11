# Research: sources/bpf-next/drivers/power/supply/acer_a500_battery.c

Source group: `group-003101-38d7c5a3e186`
Grouped report: `Docs/researches/groups/group-003101-38d7c5a3e186_research.md`

## `sources/bpf-next/drivers/power/supply/acer_a500_battery.c`
Purpose: Simple battery-gauge driver for the Acer Iconia Tab A500 that reads battery metrics from an embedded-controller regmap and exposes them through the power-supply class.

Important symbols/configuration:
- `ec_data[]` maps EC register offsets to power-supply properties.
- `struct a500_battery` holds delayed polling work, the PSY, the parent `regmap`, and cached capacity.
- `a500_battery_get_property()` handles property translation; `STATUS` is derived, `TECHNOLOGY` is fixed Li-ion, and the rest are read from the EC.
- `a500_battery_unit_adjustment()` converts EC units to power-supply units:
  - capacity-related current/voltage/design-capacity multiplied by 1000
  - temperature converted from tenths Kelvin to tenths Celsius by subtracting `2731`
  - presence coerced to boolean.
- Polling loop `a500_battery_poll_work()` refreshes capacity every 30 seconds and emits `power_supply_changed()` on change.

Dependencies:
- Parent-provided `regmap` named `"KB930"`.
- Power-supply core and `power_supply_am_i_supplied()` for charge/discharge status.
- Delayed work and PM hooks for periodic refresh.

Integration role:
- Thin adapter between the EC firmware interface and the kernel battery class.
- Uses the parent device’s firmware node for battery metadata via `psy_cfg.fwnode`.

Risks:
- No locking around cached `capacity`; probably acceptable for a tiny driver, but it is unsynchronized shared state.
- `get_property()` returns `-ENODATA` for any register-read failure, including transient EC issues; callers get no stale fallback.
- Presence is inferred from design-capacity register semantics, which is device-specific.

Study notes:
- This is a minimal reference driver: easy to compare against more complex PMIC-backed drivers.
- Behavior is intentionally poll-based rather than IRQ-driven; the only cached value is capacity, because status depends on current supply state.
