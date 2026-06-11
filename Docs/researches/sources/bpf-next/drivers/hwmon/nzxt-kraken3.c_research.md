# Research: sources/bpf-next/drivers/hwmon/nzxt-kraken3.c

Source group: `group-001892-da64fe7972dd`
Grouped report: `Docs/researches/groups/group-001892-da64fe7972dd_research.md`

## `sources/bpf-next/drivers/hwmon/nzxt-kraken3.c`
- Purpose: HID hwmon driver for newer NZXT Kraken X53/Z53/2023 families, supporting telemetry plus writable pump/fan duty control and custom 40-point temperature curves.
- Important symbols: `struct kraken3_data` manages HID buffer, completions, locks, cached sensor values, device kind, firmware version, and per-channel control state; `kraken3_write_curve()` and `kraken3_write_fixed_duty()` serialize vendor control reports; `kraken3_raw_event()` handles firmware and status reports, fault detection, and completion signaling.
- Configuration/dependencies: HID raw reports plus debugfs for firmware version; device kind selected from USB product ID; extra sysfs group exports `tempX_auto_pointY_pwm` write-only curve points. `X53` is async-only, while `Z53`/`KRAKEN2023` can be polled by command.
- Integration role: adapts a vendor-specific control protocol into standard hwmon PWM semantics, including `pwm_enable` modes (`off/manual/curve`) and cached duty reporting so fancontrol-like tools behave correctly.
- Risks: synchronization is subtle: stale reads can trigger blocking waits, reinit of completions is guarded by a spinlock, and report timing differs by device family; `kraken3_info` advertises more fan channels than many devices actually expose, relying on visibility callbacks to hide extras; control is curve-based under the hood, so “fixed duty” is emulated by flattening the curve.
- Study notes: the most protocol-heavy NZXT driver here. The distinction between X-series passive status flow and Z/2023 request-response flow is the key design split.
