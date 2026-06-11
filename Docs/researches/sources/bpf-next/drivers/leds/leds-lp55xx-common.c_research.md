# Research: sources/bpf-next/drivers/leds/leds-lp55xx-common.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-lp55xx-common.c`
- Purpose: shared implementation for TI LP55xx-family programmable LED engines. It provides register I/O wrappers, engine state transitions, firmware/program-memory loading, LED registration, sysfs controls, DT parsing, and common probe/remove.
- Important symbols/config: engine mode/exec macros (`LP55xx_MODE_*`, `LP55xx_EXEC_*`), program paging helpers, `LP55xx_MAX_PROGRAM_LENGTH`, generic sysfs handlers (`engine*_mode`, `engine*_load`, `engine*_leds`, master faders).
- Core behavior: `lp55xx_load_engine()`, `lp55xx_run_engine_common()`, `lp55xx_stop_engine()`, `lp55xx_stop_all_engine()`, `lp55xx_update_program_memory()` implement the programmable engine lifecycle; firmware is expected as ASCII hex and is loaded asynchronously via `request_firmware_nowait()`.
- Integration role: chip drivers supply `struct lp55xx_device_config`; this file uses it to abstract per-chip register layout, paging, current/brightness ops, engine-run callback, and extra sysfs groups. `lp55xx_probe()` is the main entrypoint used by LP5569/LP8501-style drivers.
- Dependencies: I2C SMBus, LED class and multicolor framework, firmware loader, GPIO/clock helpers, DT parser for `label`, `ti,charge-pump-mode`, per-LED children, and optional enable GPIO.
- Risks/study notes: firmware parser accepts ASCII bytes separated by whitespace and requires even byte count; per-chip bugs can surface through wrong `cfg` fields; engine sysfs and firmware loading share `chip->engine_idx`, so locking discipline matters; some cleanup paths rely on devm while sysfs groups are manually created/removed.
