# Research: sources/bpf-next/drivers/rtc/rtc-atcrtc100.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/rtc-atcrtc100.c`
- Purpose: Andes ATCRTC100 driver with sync-aware writes, alarm IRQ wake support, and simple time/alarm encoding using day/hour/min/sec fields.
- Important symbols: `atcrtc_dev`; `atcrtc_check_write_done`; `atcrtc_alarm_isr`; `atcrtc_alarm_clear` work item; time/alarm ops.
- Dependencies/config: MMIO regmap, `regmap_read_poll_timeout`, workqueue, PM wake IRQ, DT compatible `andestech,atcrtc100`.
- Integration role: verifies hardware ID, registers the alarm IRQ as wake source, exposes basic RTC/alarm operations, and asynchronously clears alarm-enable bits after firing.
- Risks/study notes: alarm registers only expose hour/min/sec; readback explicitly sets day/month/year to `-1`. All register writes are serialized by polling `WRITE_DONE`, which is central to correctness.
