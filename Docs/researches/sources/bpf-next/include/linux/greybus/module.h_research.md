# Research: sources/bpf-next/include/linux/greybus/module.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/greybus/module.h`
- Purpose: Greybus module container definition for grouping interfaces on a host device.
- Important symbols/config: `struct gb_module` embeds `device`, backpointer to host, host-device list link, module ID, interface count, disconnect flag, and flexible array `interfaces[]`; lifecycle APIs create/add/delete/put modules.
- Dependencies/integration: lives directly under `gb_host_device` and owns `gb_interface` objects.
- Risks: flexible-array sizing is allocation-sensitive; module/interface lifetime must align with host disconnection.
- Study notes: this is mainly an ownership/containment layer rather than a protocol layer.
