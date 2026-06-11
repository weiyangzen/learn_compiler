# Research: sources/bpf-next/drivers/input/misc/hp_sdc_rtc.c

Source group: `group-002022-9091d7452fe9`
Grouped report: `Docs/researches/groups/group-002022-9091d7452fe9_research.md`

## `sources/bpf-next/drivers/input/misc/hp_sdc_rtc.c`
- Purpose/flow: Legacy HP SDC + MSM-58321 RTC support module; it builds `hp_sdc_transaction` sequences to read BBRTC and i8042 timers and exposes the results through `/proc/driver/rtc`.
- Key symbols/config/deps/study: `hp_sdc_rtc_do_read_bbrtc()`, `hp_sdc_rtc_read_i8042timer()`, semaphore `i8042tregs`, and `hp_sdc_rtc_proc_show()` dominate the file; dependencies are HP SDC transaction APIs, procfs, and RTC/time helpers rather than the input subsystem. Risk/study note: the driver uses old global/semaphore patterns and returns plain `-1` on many failures, so error semantics are intentionally simple and dated.
