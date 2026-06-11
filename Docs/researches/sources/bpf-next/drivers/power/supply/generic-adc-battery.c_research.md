# Research: sources/bpf-next/drivers/power/supply/generic-adc-battery.c

Source group: `group-003105-f926060856c1`
Grouped report: `Docs/researches/groups/group-003105-f926060856c1_research.md`

## `sources/bpf-next/drivers/power/supply/generic-adc-battery.c`
- Minimal generic battery driver that creates a battery `power_supply` from whatever standard-named IIO channels (`voltage`, `current`, `power`, `temperature`) are present and derives charging state from external power plus an optional `charged` GPIO.
- Core logic is `gab_probe()` building a dynamic property list, `gab_read_channel()` converting processed IIO values to micro-units, and `gab_work()` updating `STATUS` as `DISCHARGING`, `CHARGING`, or `NOT_CHARGING` based on supply state and the optional finish GPIO.
- Integration is via the `adc-battery` DT compatible, IIO consumer API, optional IRQ on the `charged` GPIO, and delayed work on power changes/resume; risks are the shared static property array being rewritten at probe time, blind `*1000` scaling that assumes provider unit conventions, and the fact that only channels discovered at probe become safe to query.
