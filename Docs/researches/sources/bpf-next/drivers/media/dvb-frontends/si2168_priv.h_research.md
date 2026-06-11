# Research: sources/bpf-next/drivers/media/dvb-frontends/si2168_priv.h

Source group: `group-002120-0f3a1b48ea08`
Grouped report: `Docs/researches/groups/group-002120-0f3a1b48ea08_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/si2168_priv.h`
- Purpose: private Si2168 state and firmware-command definitions.
- Important symbols/config:
  - Firmware filenames for A20/A30/B40/D60 silicon.
  - `struct si2168_dev` stores mutex, mux, frontend, detected chip/version, firmware file, TS mode flags, and active/warm/initialized state.
  - `struct si2168_cmd` is the fixed-size command buffer used by all firmware transactions.
- Dependencies/integration:
  - Included by `si2168.c`; depends on I2C mux, firmware, and DVB frontend headers.
- Risks:
  - `SI2168_ARGLEN` bounds every command; firmware format/parser must never exceed it.
- Study notes:
  - Read this first before tracing `si2168_cmd_execute()` and probe/init paths.
