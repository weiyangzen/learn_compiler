# Research: sources/bpf-next/include/linux/pps_kernel.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/pps_kernel.h`
Core kernel PPS source API. Important pieces are `pps_source_info`, `pps_event_time`, `pps_device`, cdev registration helpers, source register/unregister/event entry points, and timestamp conversion helpers (`pps_get_ts`, `pps_sub_ts`). It integrates hardware timestamp sources with char devices, PPS params, async notification, and optional raw-clock capture under `CONFIG_NTP_PPS`. Risks are event sequencing/current-mode handling and maintaining correct real/raw timestamp pairing when applying delays or echo callbacks.
