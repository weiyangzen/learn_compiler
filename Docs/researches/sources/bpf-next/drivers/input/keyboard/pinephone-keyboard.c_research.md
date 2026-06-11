# Research: sources/bpf-next/drivers/input/keyboard/pinephone-keyboard.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/pinephone-keyboard.c`
- Purpose: I2C driver for the PinePhone keyboard accessory, including key scanning, FN-layer remapping, CRC validation, and an optional pass-through SMBus adapter.
- Important symbols/config: fixed 6×12 physical matrix plus second virtual FN layer in `ppkb_keymap`; `ppkb_update()` reads `PPKB_SCAN_CRC` block, validates CRC-8, diffs double buffers, and preserves per-key FN state for release mapping; `ppkb_adap_smbus_xfer()` tunnels SMBus operations through keyboard firmware commands.
- Dependencies/integration: regulator `vbat`, I2C IRQ, matrix keypad helper, optional child OF node `"i2c"` creating an adapter, input open/close toggling `PPKB_SYS_CONFIG_DISABLE_SCAN`.
- Risks/study notes: FN handling is subtle and stateful by column/row to ensure releases use the same logical layer as presses; probe disables scanning by default for power saving, so no events flow until input device is opened.
