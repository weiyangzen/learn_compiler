# Research: sources/bpf-next/include/linux/usb/isp116x.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/isp116x.h`
- Purpose: platform-data contract for the ISP116x host controller driver.
- Important symbols: `struct isp116x_platform_data` with board wiring flags and a timing-sensitive `delay()` callback.
- Dependencies/integration: board/platform code populates this in `platform_data`; the HCD uses it for resistor/interrupt/overcurrent/wakeup policy and bus timing gaps.
- Risks/study notes: the delay callback is not optional in practice for timing-sensitive hardware; comments encode electrical/access constraints that are not enforced by types.
