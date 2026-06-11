# Research: sources/bcc/libbpf-tools/tcppktlat.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcppktlat.h`
Shared event layout for packet-latency output. It stores IPv4/IPv6 address arrays, `delta_us`, PID/TID, ports, family, and comm. Study note: the include guard has a typo (`__TCPPKGLAT_H`), but it is self-consistent inside this file and therefore harmless locally.
