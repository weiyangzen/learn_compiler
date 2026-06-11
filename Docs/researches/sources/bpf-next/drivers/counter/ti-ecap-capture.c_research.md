# Research: sources/bpf-next/drivers/counter/ti-ecap-capture.c

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/counter/ti-ecap-capture.c`
Purpose: TI eCAP capture/timestamp Counter driver with capture event polarity arrays, overflow tracking, and PM state save/restore. Important symbols are register definitions, helpers for capture enable/disable and generic register access, count/capture/polarity/enable callbacks, static signal/count extension arrays, and ISR `ecap_cnt_isr()`. Dependencies include regmap over MMIO, runtime PM, clock control, Counter chrdev watches, and event-channel numbering fixed to four capture events plus overflow. Integration role: exposes a timestamp counter with two signals, per-event input polarity configuration, and capture registers as count extensions. Risks/study notes: enabling capture grabs a runtime PM reference and leaves it held until disable, so the `enabled` flag and remove/suspend paths are important; overflow generates one Counter event per capture channel, not a single global event.
