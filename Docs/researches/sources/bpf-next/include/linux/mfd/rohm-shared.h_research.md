# Research: sources/bpf-next/include/linux/mfd/rohm-shared.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/rohm-shared.h`
Tiny shared RTC mask header for BD70528/BD71828-style date/time/alarm fields. It centralizes BCD field masks and the alarm-enable mask used by RTC drivers. Low risk, but any mismatch here propagates to RTC encoding/decoding across multiple drivers.
