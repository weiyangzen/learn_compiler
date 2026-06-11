# Research: sources/bpf-next/drivers/virtio/virtio_rtc_arm.c

Source group: `group-003510-ed7c5da226b3`
Grouped report: `Docs/researches/groups/group-003510-ed7c5da226b3_research.md`

## `sources/bpf-next/drivers/virtio/virtio_rtc_arm.c`
Purpose: provides Arm-specific cross-timestamp parameters for virtio RTC PTP support.

Important symbols/configuration: `viortc_hw_xtstamp_params()` hardcodes `VIRTIO_RTC_COUNTER_ARM_VCT` and `CSID_ARM_ARCH_COUNTER`. No runtime feature probing here.

Dependencies: `<linux/clocksource_ids.h>`, UAPI `virtio_rtc.h`, and internal RTC driver header.

Integration role: consumed by `virtio_rtc_ptp.c` to match device-provided cross timestamps with the kernel’s system counter source.

Risks: architecture-specific hardcoding means incorrect pairing would break crosststamp support; there is no fallback logic in this file.

Study notes: this is the strong Arm implementation paired with the weak default stub in `virtio_rtc_ptp.c`.
