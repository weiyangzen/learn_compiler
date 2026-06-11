# Research: sources/bpf-next/drivers/watchdog/nct6694_wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/nct6694_wdt.c`
Nuvoton NCT6694 watchdog driver implemented as an MFD child speaking a USB-backed command protocol through `nct6694_write_msg()`/`nct6694_read_msg()`. Important symbols are the packed message formats (`nct6694_wdt_setup`, `nct6694_wdt_cmd`), per-device timeout/pretimeout module-param arrays, and IDA-assigned `wdev_idx` selecting one of up to two watchdog channels. Risks: `timeout < pretimeout` handling prints the reversed warning text (`"pretimeout < timeout"`), `get_timeleft()` collapses read failures to `0`, and command payloads use literal four-byte opcodes (`"WDTC"`, `"WDTS"`) that are protocol-critical.
