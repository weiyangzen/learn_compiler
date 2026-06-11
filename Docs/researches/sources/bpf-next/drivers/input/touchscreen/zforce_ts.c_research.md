# Research: sources/bpf-next/drivers/input/touchscreen/zforce_ts.c

Source group: `group-002037-3d93abffb902`
Grouped report: `Docs/researches/groups/group-002037-3d93abffb902_research.md`

## `sources/bpf-next/drivers/input/touchscreen/zforce_ts.c`
- Purpose: I2C driver for Neonode zForce touch controllers, using a framed command/response protocol plus unsolicited notifications.
- Important symbols/config: command helpers (`zforce_command_wait()`, `zforce_resolution()`, `zforce_scan_frequency()`, `zforce_setconfig()`), boot notification handling, `zforce_touch_event()` for up to two contacts, and a split IRQ/IRQ-thread model where the thread drains packets until the level GPIO deasserts.
- Dependencies: I2C, optional reset/IRQ GPIOs, regulator `vdd`, input MT, touchscreen properties, PM wakeup support.
- Integration role: probe resets/powers the device, waits for boot complete, fetches firmware version via `COMMAND_STATUS`, configures MT slots, and uses input open/close plus suspend/resume to start/stop sensing.
- Risks/study notes: only one outstanding command is tracked via `command_waiting`; suspend logic is subtle because wakeup-source mode may start the device even when input is closed; there is legacy GPIO-property compatibility code alongside the newer named-GPIO path.
