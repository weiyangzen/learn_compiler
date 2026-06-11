# Research: sources/bpf-next/drivers/watchdog/advantech_ec_wdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/advantech_ec_wdt.c`
- Purpose: watchdog driver for Advantech systems with an ITE-based embedded controller accessed through EC command/data ports.
- Important symbols/config: fixed EC I/O region `0x299-0x29a`, EC commands (`EC_CMD_WDT_START/STOP/RESET`, `EC_CMD_COMM`) and register selectors for enable/reset delays. Module param `timeout` is bounded by `MIN_TIME..MAX_TIME`.
- Hardware protocol: `adv_ec_wdt_timing_gate` enforces a 10 ms minimum delay between EC I/O accesses; all `inb/outb` go through wrappers. `adv_ec_wdt_set_timeout` programs EC delay registers in 100 ms units.
- Dependencies/integration: modern watchdog core driver using `struct watchdog_device`, `watchdog_ops`, `devm_watchdog_register_device`, and `isa_register_driver`. Startup probes EC presence by issuing `EC_CMD_EC_PROBE` and checking `EC_MAGIC`.
- Risks: timing requirements are critical; bypassing wrappers would likely break hardware communication. Probe is ISA/port based and assumes the EC responds exactly as expected. Timeout programming silently truncates to 16-bit split fields after scaling.
- Study notes: unlike the older miscdevice drivers nearby, this one cleanly uses framework helpers such as `watchdog_init_timeout`, `watchdog_stop_on_reboot`, and `watchdog_stop_on_unregister`.
