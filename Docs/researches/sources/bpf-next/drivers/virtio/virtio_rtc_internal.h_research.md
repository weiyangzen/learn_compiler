# Research: sources/bpf-next/drivers/virtio/virtio_rtc_internal.h

Source group: `group-003510-ed7c5da226b3`
Grouped report: `Docs/researches/groups/group-003510-ed7c5da226b3_research.md`

## `sources/bpf-next/drivers/virtio/virtio_rtc_internal.h`
Purpose: internal interface contract for the virtio RTC subsystem.

Important symbols/configuration: forward declarations for `viortc_dev`, `viortc_class`, and `viortc_ptp_clock`; prototypes for request helpers, RTC/PTP hooks, and `viortc_hw_xtstamp_params()`. `IS_ENABLED(CONFIG_VIRTIO_RTC_PTP)` and `IS_ENABLED(CONFIG_VIRTIO_RTC_CLASS)` decide whether real implementations or inline stubs are exposed.

Dependencies: device model, PTP kernel headers, standard kernel types/errors.

Integration role: shared header tying together driver core, RTC class bridge, platform-specific crosststamp provider, and PTP support without exposing those internals outside the subsystem.

Risks: stub behavior matters: PTP register returns `NULL`, PTP unregister returns `-ENODEV`, RTC class init/register return `ERR_PTR(-ENODEV)`/`-ENODEV`; callers must distinguish “feature compiled out” from runtime device errors.

Study notes: compile-time feature gating is centralized here, so most callers can write straight-line code with normal error checks.
