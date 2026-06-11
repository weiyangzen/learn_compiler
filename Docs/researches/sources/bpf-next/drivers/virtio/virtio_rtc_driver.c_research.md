# Research: sources/bpf-next/drivers/virtio/virtio_rtc_driver.c

Source group: `group-003510-ed7c5da226b3`
Grouped report: `Docs/researches/groups/group-003510-ed7c5da226b3_research.md`

## `sources/bpf-next/drivers/virtio/virtio_rtc_driver.c`
Purpose: main virtio RTC driver. It discovers queues, builds request/response messages, exposes clocks as RTC/PTP devices, handles alarm notifications, and manages probe/remove/freeze/restore.

Important symbols/configuration: `struct viortc_dev` holds virtqueues, RTC/PTP registrations, and alarm buffers; `struct viortc_msg` models an async requestq transaction with completion and refcount; message helper macros (`VIORTC_DECLARE_MSG_HDL_ONSTACK`, `VIORTC_MSG_WRITE`, `VIORTC_MSG_READ`) encode/decode little-endian virtio RTC messages. `VIORTC_REQUESTQ` and `VIORTC_ALARMQ` define queue order.

Dependencies: virtio queue APIs, UAPI `virtio_rtc.h`, RTC/PTP helper modules via `virtio_rtc_internal.h`, PM sleep hooks, and device feature bits like `VIRTIO_RTC_F_ALARM`.

Integration role: owns virtio transport interaction for this subsystem. Higher-level class/PTP code calls `viortc_read*`, `viortc_set_alarm*`, etc., which all funnel through `viortc_msg_xfer()` over the request queue.

Risks: message lifetime is subtle because timeouts intentionally leave completion ownership to the callback/device removal path; queue callbacks disable/re-enable interrupts in a loop and depend on correct locking; restore path unconditionally indexes `VIORTC_ALARMQ` before the `have_alarms` check, so its safety depends on the feature layout established earlier; short or malformed responses are treated as hard protocol errors.

Study notes: follow the probe sequence: allocate `viortc_dev` -> init queues -> `virtio_device_ready()` -> fetch clock inventory -> register RTC/PTP -> pre-populate alarmq. The callback path is reusable: `viortc_do_cb()` drains used buffers and delegates queue-specific handling.
