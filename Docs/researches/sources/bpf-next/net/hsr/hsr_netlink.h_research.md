# Research: sources/bpf-next/net/hsr/hsr_netlink.h

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/hsr/hsr_netlink.h`
Small interface header exposing HSR netlink init/exit and the two async notification helpers. Dependencies are minimal: module/ethernet headers plus forward declarations of `hsr_priv`/`hsr_port`. Its integration role is to decouple callers that report ring errors or node-down events from the netlink implementation. Study note: it is purely API surface, so behavior lives entirely in `hsr_netlink.c`.
