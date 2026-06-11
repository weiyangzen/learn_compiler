# Research: sources/bpf-next/drivers/input/touchscreen/chipone_icn8318.c

Source group: `group-002032-261fe5c0923c`
Grouped report: `Docs/researches/groups/group-002032-261fe5c0923c_research.md`

## `sources/bpf-next/drivers/input/touchscreen/chipone_icn8318.c`
- Purpose: small I2C multitouch driver for ChipOne ICN8318 with wake GPIO and simple suspend-to-hibernate behavior.
- Important symbols/config:
  - `ICN8318_REG_TOUCHDATA` returns a packed `struct icn8318_touch_data` with up to 5 contacts.
  - Touch activity is inferred from event codes via `icn8318_touch_active()`.
  - Power register supports active/monitor/hibernate modes, but the driver only explicitly uses hibernate on stop.
- Dependencies/integration:
  - Uses raw `i2c_transfer`, input MT slots, touchscreen property parsing, GPIO wake line, OF matching, and simple PM.
  - Probe requires IRQ and a `wake` GPIO, parses touchscreen size/orientation properties, initializes 5 MT slots, requests threaded IRQ, stops the device initially, then registers input.
- Runtime behavior:
  - `start()` enables IRQ and asserts wake GPIO.
  - IRQ handler fetches one touch-data frame, ignores unsupported softbutton events, reports active slots, and syncs the MT frame.
- Risks:
  - Softbutton support is explicitly ignored because there is no binding-to-keycode mapping; such events are dropped.
  - `icn8318_read_touch_data()` returns the raw `i2c_transfer()` count; probe/IRQ only treat `< 0` as failure, so partial transfer semantics rely on bus-core guarantees.
- Study notes: this is one of the cleanest “modern MT slots + touchscreen_parse_properties” examples in the group.
