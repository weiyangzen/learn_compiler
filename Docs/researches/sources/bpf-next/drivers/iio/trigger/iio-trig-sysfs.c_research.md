# Research: sources/bpf-next/drivers/iio/trigger/iio-trig-sysfs.c

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/iio/trigger/iio-trig-sysfs.c`
- **Purpose:** User-managed trigger provider where triggers are created/removed and fired through sysfs.
- **Key symbols:** Global `iio_sysfs_trig_list`; control device `iio_sysfs_trigger` with `add_trigger`/`remove_trigger`; per-trigger `trigger_now` attribute queues `irq_work` that calls `iio_trigger_poll()`.
- **Dependencies:** IIO bus/trigger core, sysfs device model, `irq_work`, global list/mutex management.
- **Integration role:** Acts as a manual trigger injection tool for testing and simple orchestration without hardware timing.
- **Risks / study notes:** Lifetime is hand-managed with both module refs and a global linked list. Trigger IDs are user-chosen and must be unique. Polling is asynchronous via `irq_work`, so sysfs writes only queue the trigger.
