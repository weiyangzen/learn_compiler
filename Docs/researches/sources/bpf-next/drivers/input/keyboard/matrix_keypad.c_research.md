# Research: sources/bpf-next/drivers/input/keyboard/matrix_keypad.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/matrix_keypad.c`
- Purpose: generic GPIO matrix keypad driver used by many boards with row IRQs and software scanning/debounce.
- Important symbols/config: `struct matrix_keypad` tracks GPIO descriptors, per-column last state, wake IRQ bitmap, delays, and `drive_inactive_cols`; scan worker `matrix_keypad_scan()` toggles columns and diffs `last_key_state`; IRQ handler disables row IRQs and schedules delayed scan.
- Dependencies/integration: device properties control debounce and scan delays, `matrix_keypad_build_keymap()` populates keymap, optional wakeup via `wakeup-source/linux,wakeup`; open/close manages scan lifecycle rather than clocks.
- Risks/study notes: correctness depends on electrical behavior when inactive columns are set Hi-Z vs driven low; rescan-after-scan logic compares initial and final row state to catch races, which is subtle but important for avoiding missed transitions.
