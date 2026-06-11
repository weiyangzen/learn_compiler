# Research: sources/bpf-next/include/linux/greybus/hd.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/greybus/hd.h`
- Purpose: Greybus host-device abstraction and host-controller driver interface.
- Important symbols/config: `struct gb_hd_driver` supplies callbacks for CPort allocation/lifecycle, message send/cancel, latency tagging, and raw output; `struct gb_host_device` stores bus identity, lists of modules/connections, `ida` CPort allocator, CPort count, buffer limits, SVC pointer, and flexible private storage.
- Dependencies/integration: central anchor for modules, interfaces, connections, and SVC; public helpers manage host-device creation/add/delete/shutdown and CPort reservation/allocation.
- Risks: host drivers must implement transport callbacks consistently with operation core expectations; `hd_priv[]` size/alignment is part of driver setup contract.
- Study notes: `gb_hd_output()` exposes a lower-level request path distinct from normal operation/message send.
