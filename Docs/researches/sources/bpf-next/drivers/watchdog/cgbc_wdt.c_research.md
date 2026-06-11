# Research: sources/bpf-next/drivers/watchdog/cgbc_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/cgbc_wdt.c`
- Purpose: Congatec Board Controller watchdog driver using controller command packets instead of direct MMIO/register access.
- Key symbols/config: `struct cgbc_wdt_cmd_cfg` packed 15-byte command, params `timeout`, `pretimeout`, `nowayout`, commands `CGBC_WDT_CMD_INIT`/`TRIGGER`, and pretimeout-triggered action encoding in `cgbc_wdt_start()`.
- Dependencies/integration: depends on parent CGBC MFD and `cgbc_command()` transport; watchdog ops support start/stop/ping/set_timeout/set_pretimeout; hardware timeout units are milliseconds packed into 24-bit little-endian byte arrays.
- Risks/study notes: timeout and pretimeout are recomposed into two phases (`timeout - pretimeout`, then `pretimeout`); if timeout is reduced below pretimeout, pretimeout is silently reset to zero; action encoding is numeric/opaque in this file, so controller protocol definitions in the MFD layer are important follow-up context.
