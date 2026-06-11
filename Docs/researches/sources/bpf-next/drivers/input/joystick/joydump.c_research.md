# Research: sources/bpf-next/drivers/input/joystick/joydump.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/joydump.c`
- Purpose: diagnostic module that dumps raw or cooked gameport activity to the kernel log instead of acting like a normal controller driver.
- Important symbols/config: `struct joydump { time, data; }`; `joydump_connect()` attempts raw mode first, falls back to cooked mode, logs results, and in raw mode records up to `BUF_SIZE` edge transitions with timestamps.
- Dependencies/integration: gameport open/read/trigger APIs and `printk` logging; disconnect only closes the port.
- Risks/study notes: this is intentionally intrusive and log-heavy; raw capture uses disabled IRQs and busy-waits; useful as protocol reverse-engineering scaffolding rather than end-user input support.
