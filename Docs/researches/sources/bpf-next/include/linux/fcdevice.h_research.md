# Research: sources/bpf-next/include/linux/fcdevice.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/fcdevice.h`
- Purpose: kernel-side helper declaration for Fibre Channel network devices.
- Important symbols: `alloc_fcdev(int sizeof_priv)` under `__KERNEL__`.
- Dependencies/integration: imports `<linux/if_fc.h>` for link-layer definitions; intended for network drivers allocating `struct net_device` with FC semantics and private storage.
- Risks/study notes: minimal legacy header; there is no userspace-facing content here beyond transitive link-layer constants.
