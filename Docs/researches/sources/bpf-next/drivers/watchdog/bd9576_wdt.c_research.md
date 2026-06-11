# Research: sources/bpf-next/drivers/watchdog/bd9576_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/bd9576_wdt.c`
- Purpose: ROHM BD9576MUF/BD9573MUF platform watchdog driver using two GPIOs for enable/ping plus PMIC regmap programming for watchdog mode selection.
- Key symbols/config: `struct bd9576_wdt_priv`, module param `nowayout`, `rohm,hw-timeout-ms` property, GPIO names `rohm,watchdog-enable` and `rohm,watchdog-ping`, timeout helpers `find_closest_fast()/find_closest_slow*()`, `bd957x_set_wdt_mode()` programming `BD957X_REG_WDT_CONF`.
- Dependencies/integration: depends on parent MFD exposing a `regmap` and firmware node GPIOs; registers a `watchdog_device` with only start/stop/ping ops, fixed userspace timeout `WATCHDOG_TIMEOUT`, hardware heartbeat bounds derived from DT.
- Risks/study notes: timeout encoding is quantized and can reject unsupported windows; “window mode” is selected when two timeout values are supplied; stop fully disables via GPIO unless `nowayout`; driver never exposes `set_timeout`, so runtime timeout changes rely on watchdog core heartbeat pacing rather than reprogramming hardware.
