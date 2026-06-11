# Research: sources/bpf-next/drivers/input/keyboard/dlink-dir685-touchkeys.c

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/dlink-dir685-touchkeys.c`
- Purpose: one-off I2C touchkey driver for the DIR-685 router front panel.
- Important symbols/config: `struct dir685_touchkeys`; fixed 6-byte input packet with pressed bits taken from the final big-endian 16-bit field; hardcoded 7-key code table; one-time backlight-max command `{ 0xa7, 0x40 }`.
- Dependencies/integration: depends on raw I2C transfer APIs, threaded IRQs, and the input subsystem.
- Risks: protocol parsing is fixed and device-specific, with little validation beyond read length; one key is intentionally `KEY_RESERVED` because the author could not activate it; brightness setup failure is only warned, not fatal.
- Study notes: the driver keeps a cached `cur_key` bitmask and reports only transitions; the exposed keys are directional navigation, Enter, and WPS.
