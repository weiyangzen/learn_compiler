# Research: sources/bpf-next/drivers/input/misc/cobalt_btns.c

Source group: `group-002021-d5c2f716edfe`
Grouped report: `Docs/researches/groups/group-002021-d5c2f716edfe_research.md`

## `sources/bpf-next/drivers/input/misc/cobalt_btns.c`
- Purpose: polled MMIO button driver for Cobalt hardware.
- Important symbols: debounce constants `BUTTONS_POLL_INTERVAL` and `BUTTONS_COUNT_THRESHOLD`, `cobalt_map[]`, `struct buttons_dev`, and polling handler `handle_buttons()`.
- Dependencies: platform MMIO resource, input polling.
- Integration role: maps a memory-mapped status register to key events with simple count-based debounce and `MSC_SCAN` reporting.
- Risks: uses `devm_ioremap()` directly rather than a resource-request helper; no IRQ path, so latency/power tradeoffs are fixed by the 30 ms poll interval.
- Study notes: press/release only fires once the count crosses or drops below the threshold, so chatter suppression is built into the polling loop.
