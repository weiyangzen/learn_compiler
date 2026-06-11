# Research: sources/bpf-next/drivers/input/keyboard/charlieplex_keypad.c

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/charlieplex_keypad.c`
- Purpose: polled GPIO charlieplex keypad driver that drives one line high at a time and reads the others to detect a single closed switch.
- Important symbols/config: `struct charlieplex_keypad`; debounce fields `debounce_threshold`, `debounce_count`, `debounce_code`, `current_code`; configurable `poll-interval`, `debounce-delay-ms`, `settling-time-us`.
- Dependencies/integration: uses GPIO descriptor arrays, matrix-keypad keymap helpers, polled input infrastructure, and firmware properties.
- Risks: visible code treats scan code `0` specially/incorrectly in `charlieplex_keypad_report_key()` (`> 0` / truthy checks), so the `(row0,col0)` key cannot be reported/released correctly; scan loop returns after the first detected key, so simultaneous presses are not represented.
- Study notes: line names are generated dynamically for GPIO consumer labeling; debounce is based on repeated identical poll results rather than IRQ timestamps.
