# Research: sources/bpf-next/include/linux/fddidevice.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/fddidevice.h`
- Purpose: kernel-side helper declarations for FDDI network devices.
- Important symbols: `fddi_type_trans()` and `alloc_fddidev()`.
- Dependencies/integration: imports `<linux/if_fddi.h>` and is only relevant in kernel builds. Used by network drivers to classify packets and allocate FDDI `net_device` instances.
- Risks/study notes: small legacy networking interface; behavior depends on implementations elsewhere.
