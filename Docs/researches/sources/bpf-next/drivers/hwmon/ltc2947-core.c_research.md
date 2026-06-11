# Research: sources/bpf-next/drivers/hwmon/ltc2947-core.c

Source group: `group-001889-ad9c1a6787cd`
Grouped report: `Docs/researches/groups/group-001889-ad9c1a6787cd_research.md`

## `sources/bpf-next/drivers/hwmon/ltc2947-core.c`
- Purpose: shared hwmon core for LTC2947 power/energy monitor. It implements register paging, raw register I/O via `regmap`, unit conversions, threshold/history reset logic, PM suspend/resume, and hwmon channel registration.
- Important symbols: `struct ltc2947_data` stores `regmap`, device pointer, computed `lsb_energy`, and GPIO-output capability. `ltc2947_val_read()` / `ltc2947_val_write()` are the central paged accessors for 16/24/48-bit values with sign extension. `ltc2947_setup()` programs defaults, optional external clock handling, accumulator/GPIO properties, and continuous mode.
- Configuration/dependencies: depends on `regmap`, hwmon core, optional clock input, and firmware properties such as `adi,accumulator-ctl-pol`, `adi,accumulation-deadband-microamp`, `adi,gpio-out-pol`, and `adi,gpio-in-accum`. Page 0 vs page 1 matters for live data vs thresholds.
- Integration role: exported `ltc2947_core_probe()`, `ltc2947_pm_ops`, and `ltc2947_of_match` are consumed by bus front-ends. Hwmon exposure is rich: voltage, current, power, temperature, fan-threshold temperature, and 64-bit energy.
- Risks: shared page register means concurrent accesses rely on regmap serialization; wrong page assumptions would corrupt readings/writes. Unit conversions are hand-coded and easy to regress. Alarm reads intentionally bulk-read a contiguous status block because the datasheet requires it; changing that would break alarm semantics. There is a likely typo/comment mismatch in energy scaling comments (`10E9` wording) and a visible bug in `hwmon_temp_max/min` writes using `val - 550` while reads use `+5500`, which looks suspicious and worth validating against datasheet/math.
- Study notes: the core is mostly a translation layer from datasheet encodings to hwmon ABI. Trace sensor paths through `ltc2947_read_*`, then compare with `ltc2947_write_*` and visibility helpers to understand what userspace can actually manipulate.
