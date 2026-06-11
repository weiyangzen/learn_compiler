# Research: sources/bpf-next/drivers/input/touchscreen/zinitix.c

Source group: `group-002037-3d93abffb902`
Grouped report: `Docs/researches/groups/group-002037-3d93abffb902_research.md`

## `sources/bpf-next/drivers/input/touchscreen/zinitix.c`
- Purpose: I2C multitouch driver for Zinitix BT4xx/BT5xx/AT100 family capacitive controllers.
- Important symbols/config: register helpers (`zinitix_read_data`, `zinitix_write_u16`, `zinitix_write_cmd`), startup sequence in `zinitix_send_power_on_sequence()`, controller init in `zinitix_init_touch()`, and IRQ parsing of `struct touch_event` plus optional capacitive button events from a chip-specific icon-status register.
- Dependencies: regulators (`vcca`/`vdd` or legacy `vdd`/`vddo` naming), I2C, input MT, optional `linux,keycodes`, DT property `zinitix,mode`, and touchscreen property parsing.
- Integration role: probe initializes regulators, IRQ, optional key mappings, and input device; actual hardware bring-up happens on input open or resume via `zinitix_start()`.
- Risks/study notes: only touch mode `2` is accepted despite the register set suggesting multiple modes; max supported fingers are hard-coded to 5 in the event struct and slot count; error handling still clears interrupt status after IRQ failures, which is safe for liveness but can mask repeated faults.
