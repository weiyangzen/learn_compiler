# Research: sources/bpf-next/drivers/input/input-poller.c

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/input-poller.c`
- Purpose: helper infrastructure for polling-based input devices, including sysfs-configurable poll interval control.
- Important symbols: `struct input_dev_poller`, delayed-work loop (`input_dev_poller_queue_work`, `input_dev_poller_work`), setup/start/stop APIs, sysfs attributes `poll`, `max`, `min`, and `input_poller_attribute_group`.
- Dependencies: workqueues, input device mutex, jiffies conversion, exported setup setters/getters.
- Integration role: attached to `input_dev->poller`; input core starts/stops it on open/close and exposes poll interval via device sysfs.
- Risks/study notes: poll function is run immediately on start before delayed scheduling; sysfs writes cancel and requeue work only when `input_device_enabled()` under `input->mutex`.
