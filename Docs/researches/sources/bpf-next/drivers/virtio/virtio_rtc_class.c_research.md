# Research: sources/bpf-next/drivers/virtio/virtio_rtc_class.c

Source group: `group-003510-ed7c5da226b3`
Grouped report: `Docs/researches/groups/group-003510-ed7c5da226b3_research.md`

## `sources/bpf-next/drivers/virtio/virtio_rtc_class.c`
Purpose: wraps one virtio RTC clock as a Linux RTC class device, exposing time/alarm operations to userspace.

Important symbols/configuration: `struct viortc_class` binds `viortc_dev`, `rtc_device`, `vio_clk_id`, and a `stopped` flag protected by `rtc_lock()`. `viortc_class_ops` wires `.read_time`, `.read_alarm`, `.set_alarm`, `.alarm_irq_enable`. `viortc_class_init()` disables unsupported RTC features and sets `rtc->range_max`.

Dependencies: RTC core, time conversion helpers, overflow checks, internal messaging helpers like `viortc_read()`, `viortc_set_alarm()`, and `viortc_set_alarm_enabled()`.

Integration role: created by the core driver only for suitable UTC-like clocks. `viortc_class_alarm()` converts virtio alarm notifications into `rtc_update_irq()` events.

Risks: only one RTC-class clock is supported by the core; `stopped` must be respected during teardown to avoid accessing dead queues; nanosecond-to-seconds conversion drops subsecond precision by design; alarm time overflow is explicitly rejected.

Study notes: `viortc_class_get_locked()` is the gatekeeper for all RTC ops; removal path uses `viortc_class_stop()` rather than unregister-time synchronization in this file.
