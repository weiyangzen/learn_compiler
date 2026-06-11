# Research: sources/bpf-next/include/linux/ceph/osdmap.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/ceph/osdmap.h`
Purpose: model the cluster OSD map, PG/SPG identities, pool metadata, object locators/IDs, CRUSH-locality helpers, placement mappings, and decode/apply APIs. It depends on `decode.h`, `types.h`, and CRUSH headers, integrates as the placement/routing layer used by OSD clients, and risks are high around map epoch transitions, inline-vs-heap object-id storage, RB-tree ownership for temp/upmap structures, and correct handling of replicated vs EC pool behavior.
