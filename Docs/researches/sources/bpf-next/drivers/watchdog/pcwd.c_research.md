# Research: sources/bpf-next/drivers/watchdog/pcwd.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/pcwd.c`
ISA Berkshire PC Watchdog driver with legacy miscdevice interfaces for `/dev/watchdog` and optional `/dev/temperature`, plus an internal kernel timer that periodically re-pings the hardware. Important areas are ISA command mode handling (`send_isa_command()`, `set_command_mode()`), revision A vs C differences, boot-status/temperature support, and heartbeat sourcing from DIP switches when the module parameter is `0`. Clear bug/risk: `WDIOC_SETOPTIONS` on revision C performs enable/disable work but still unconditionally returns `-EINVAL`.
