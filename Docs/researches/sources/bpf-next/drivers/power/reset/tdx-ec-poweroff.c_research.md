# Research: sources/bpf-next/drivers/power/reset/tdx-ec-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/tdx-ec-poweroff.c`
Purpose: Toradex SMARC embedded-controller restart/poweroff driver over I2C.

Important symbols/config: strict `regmap_config` exposes only ID/version reads and volatile command register `EC_CMD_REG`; probe reads chip ID and firmware version, then registers firmware-priority sys_off handlers that send `EC_CMD_POWEROFF` or `EC_CMD_RESET`.

Dependencies/integration: I2C regmap, OF compatible `toradex,smarc-ec`, SYS_OFF priorities.

Risks/study notes: handlers only delay and warn after sending commands; there is no EC status polling, so completion is assumed.
