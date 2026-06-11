# Research: sources/bpf-next/drivers/watchdog/sbc7240_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/sbc7240_wdt.c`
- Purpose/integration: miscdevice watchdog for IEI NANO7240/SBC7240 using simple enable/disable/set-timeout I/O ports and bitflag-based open/close state.
- Key symbols/config: `wdt_status` tracks open/enabled/expect-close bits; `wdt_set_timeout()` writes timeout directly to `SBC7240_SET_TIMEOUT_PORT`; magic close uses `'V'`; reboot notifier disables on shutdown.
- Risks/study notes: disable port `0x043` is used without requesting the region because system timer already owns it; only 1..255 second timeouts are valid; driver has no bootstatus support.
