# Research: sources/bpf-next/drivers/watchdog/sbc_fitpc2_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/sbc_fitpc2_wdt.c`
- Purpose/integration: miscdevice watchdog for CompuLab SBC-FITPC2, gated by DMI board name and controlled through a command/data port protocol.
- Key symbols/config: `wdt_send_data()` sequences writes with long sleeps; `margin` must be 31..255 seconds; `wdt_enable()` turns interface on then programs reboot timeout; magic-close state is tracked with `wdt_status` bits under a mutex.
- Risks/study notes: every keepalive re-sends full interface enable + timeout programming, so ping cost is high; module only loads when `DMI_BOARD_NAME` contains `"SBC-FITPC2"`; write path returns `0` when `nowayout` is set and input length is nonzero, which is unusual.
