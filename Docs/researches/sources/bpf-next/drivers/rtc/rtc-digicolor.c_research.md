# Research: sources/bpf-next/drivers/rtc/rtc-digicolor.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-digicolor.c`
- Purpose: Conexant Digicolor MMIO RTC driver with command-sequenced reads/writes and single alarm IRQ.
- Important symbols/config: `dc_rtc_cmds()` sends small command programs (`CMD_READ`, `CMD_WRITE`, `CMD_RESET`) and polls `DC_RTC_GO_BUSY`; time is reconstructed as `REFERENCE + TIME`; alarm stores an offset from `REFERENCE`.
- Dependencies/integration/risk notes: uses platform MMIO, `readb_poll_timeout`, IRQ, and RTC core; `read_alarm()` treats `pending` as “alarm time still in the future” rather than “interrupt latched,” which is worth noting when comparing alarm semantics across drivers.
