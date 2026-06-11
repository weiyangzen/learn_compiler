# Research: sources/bpf-next/drivers/power/supply/bq27xxx_battery_hdq.c

Source group: `group-003104-a096db48d8bb`
Grouped report: `Docs/researches/groups/group-003104-a096db48d8bb_research.md`

## `sources/bpf-next/drivers/power/supply/bq27xxx_battery_hdq.c`
- Purpose: HDQ/1-wire transport glue for the common BQ27xxx core, specifically for `BQ27000`-style devices.
- Important symbols/config: module parameter `F_ID` optionally overrides the W1 family ID; `bq27xxx_battery_hdq_read()` handles single-byte and stable two-byte reads by rereading the high byte until it stops changing.
- Dependencies/integration: Linux `w1` family registration, `struct w1_slave`, and the common core’s `bq27xxx_battery_setup()/teardown()`.
- Integration role: `add_slave` allocates a `bq27xxx_device_info`, hardcodes `chip = BQ27000`, installs only a `read` callback, and registers the shared battery power-supply.
- Risks/study notes: no write or bulk-read/write transport hooks are provided, so core features that need them are unavailable on HDQ; 16-bit reads only retry three times before `-EIO`, making bus instability surface directly as battery-read failures.
