# Research: sources/bpf-next/drivers/input/touchscreen/ipaq-micro-ts.c

Source group: `group-002035-f7e73b7adfaf`
Grouped report: `Docs/researches/groups/group-002035-f7e73b7adfaf_research.md`

## `sources/bpf-next/drivers/input/touchscreen/ipaq-micro-ts.c`
Purpose: tiny platform/input bridge for the iPAQ Atmel micro companion touchscreen, turning 4-byte big-endian microcontroller messages into `ABS_X/ABS_Y` plus `BTN_TOUCH`. Important symbols: `micro_ts_receive()` interprets `len == 4` as press/move and `len == 0` as release; `micro_ts_toggle_receive()` installs/removes the callback under `micro->lock`; `micro_ts_open/close` and PM hooks gate reception to the input device enabled state. Dependencies/integration: depends on `struct ipaq_micro` callback slots from `linux/mfd/ipaq-micro.h`, Linux input core, and platform-driver probing from the parent MFD cell. Risks/study notes: assumes only two message shapes and hardcodes 10-bit ranges `0..1023`; callback ownership is shared mutable state on the parent device, so lifetime/ordering with suspend, close, or sibling users matters.
