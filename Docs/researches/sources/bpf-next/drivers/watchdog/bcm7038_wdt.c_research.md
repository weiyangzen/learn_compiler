# Research: sources/bpf-next/drivers/watchdog/bcm7038_wdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/bcm7038_wdt.c`
- Purpose: Broadcom 63xx/7038 watchdog driver using a command register with explicit start/stop magic sequences.
- Important symbols/config: `WDT_START_1/2` and `WDT_STOP_1/2` handshake values, `WDT_TIMEOUT_REG`, `WDT_CMD_REG`, optional clock source with fallback `WDT_DEFAULT_RATE`, and global `nowayout`.
- Hardware behavior: start programs timeout then writes the two start commands; stop writes the two stop commands. `set_timeout` explicitly stops and restarts because timeout cannot be changed while running.
- Dependencies/integration: DT compatibles `"brcm,bcm6345-wdt"` and `"brcm,bcm7038-wdt"`, optional platform data for clock name, watchdog core registration, and suspend/resume hooks that stop/start active hardware.
- Risks: endianness handling is special-cased for big-endian MIPS using raw accessors. `get_timeleft` reads from `WDT_CMD_REG`, which is unusual and hardware-specific. If the clock cannot be queried, timeout accuracy falls back to a fixed 27 MHz assumption.
- Study notes: this driver is mostly conventional except for the magic start/stop command protocol and the endian-sensitive register helpers.
