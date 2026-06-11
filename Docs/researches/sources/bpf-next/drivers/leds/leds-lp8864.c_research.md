# Research: sources/bpf-next/drivers/leds/leds-lp8864.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-lp8864.c`
- Purpose: I2C LED driver for TI LP8864/LP8866, focused on a single brightness-controlled display cluster LED interface.
- Important symbols/config: 16-bit regmap (`val_bits = 16`, little-endian), `LP8864_BRT_CONTROL`, `LP8864_USER_CONFIG1`, status-message tables, `led_status_mask`.
- Core behavior: `lp8864_fault_check()` decodes supply/boost/LED status registers, logs warnings, clears writable fault bits, and suppresses repeated logging for sticky power-cycle faults; brightness is a scaled 16-bit write to `LP8864_BRT_CONTROL`.
- Integration role: probe enables regulator/GPIO, switches brightness mode to register-controlled (`LP8864_BRT_MODE_REG`), verifies faults, then registers one LED child.
- Dependencies: regmap/regulator/GPIO/OF/LED core.
- Risks/study notes: only the first available child node is used; status handling deliberately writes back broad values to clear writable bits and ignores RO bits; no locking around brightness/fault paths, relying on regmap/device serialization.
