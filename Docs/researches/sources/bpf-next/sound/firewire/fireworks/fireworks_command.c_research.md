# Research: sources/bpf-next/sound/firewire/fireworks/fireworks_command.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fireworks/fireworks_command.c`
- Purpose: Implements proprietary Fireworks command transactions used for hwinfo, transport mode, clock source, and sample-rate control.
- Important symbols/configuration: `efw_transaction()` builds a `struct snd_efw_transaction`, manages even kernel sequence numbers above `SND_EFW_TRANSACTION_USER_SEQNUM_MAX`, validates response header fields, and copies response params. Categories/commands are encoded with local enums (`EFC_CAT_*`, `EFC_CMD_*`).
- Dependencies/integration: Uses `snd_efw_transaction_run()` as the transport, and higher-level helpers like `snd_efw_command_get_hwinfo()` / `snd_efw_command_set_sampling_rate()` are consumed by probe, proc, and PCM open/reserve paths.
- Risks: Error reporting collapses all non-OK device status to `-EIO` after logging. `command_set_clock()` sleeps 150 ms after set because firmware may lag reads; callers inherit that synchronous delay.
- Study notes: The command format is big-endian and versioned; response `seqnum` handling is delegated to the lower transaction layer.
