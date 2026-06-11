# Research: sources/bpf-next/drivers/iio/accel/kxsd9.c

Source group: `group-001923-8d450b9bb34c`
Grouped report: `Docs/researches/groups/group-001923-8d450b9bb34c_research.md`

## `sources/bpf-next/drivers/iio/accel/kxsd9.c`
Purpose: shared KXSD9 accelerometer implementation exposing raw XYZ/AUX readings, scale/offset controls, triggered buffer support, mount matrix, regulators, and runtime PM.

- State is in `struct kxsd9_state`: `regmap`, `device`, mount matrix, two regulators (`vdd`, `iovdd`), cached `scale`.
- Channel model: 3 accel channels plus 1 AUX voltage channel and soft timestamp; accel samples are 12-bit unsigned packed in BE16 with `shift = 4`.
- Key data paths:
  - `kxsd9_read_raw()` reads bulk register data, returns raw/offset/scale.
  - `kxsd9_write_raw()` only supports scale changes.
  - `kxsd9_trigger_handler()` bulk-reads X/Y/Z/AUX into a packed buffer and pushes with timestamp.
- Power management:
  - `kxsd9_power_up()` enables regulators, writes `CTRL_B/CTRL_C`, sleeps 20 ms.
  - `kxsd9_power_down()` clears enable bit, then disables regulators.
  - runtime PM ops are exported with `EXPORT_NS_RUNTIME_DEV_PM_OPS`.
- Integration role: `kxsd9_common_probe()` allocates the IIO device, reads mount matrix, acquires regulators, sets defaults, installs triggered buffer, registers the device, and enables autosuspend. Transport drivers only supply regmap/name.
- Risks:
  - `kxsd9_common_probe()` calls `kxsd9_power_up(st);` without checking its return value.
  - `pm_runtime_get_sync()` return values are ignored in read/write/buffer paths; failures do not abort subsequent register I/O.
  - `read_raw(scale)` reads hardware register even though `st->scale` is cached for power-down scenarios; behavior depends on PM having resumed correctly.
- Study note: `kxsd9_micro_scales[]` is intentionally reverse-ordered to match full-scale bit values.
