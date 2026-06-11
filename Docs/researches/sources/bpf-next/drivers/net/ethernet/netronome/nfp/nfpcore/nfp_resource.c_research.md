# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_resource.c

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_resource.c`
- Purpose: acquires named firmware-published resources from the on-device resource table, using CPP mutexes for exclusion.
- Important symbols/configuration: resource table lives at MU target `0x8100000000`; `struct nfp_resource_entry` documents on-device table entry layout; `nfp_resource_acquire()` finds an entry by CRC32 key, allocates a mutex for that entry, and locks it; getters expose CPP ID, address, and size; `nfp_resource_table_init()` reclaims stale locks.
- Dependencies/integration: built on `nfp_cpp_mutex_*` and generic CPP reads; used by HWInfo, NFFW, NSP, and likely other subsystems to discover firmware-owned objects safely.
- Risks: name lookup uses fixed 8-byte CRC keys, so the driver trusts firmware table contents after key match. Resource acquisition is lock-based and sleep-retry-driven, so a wedged owner can stall users until timeout.
- Study notes: this is the discovery/locking substrate for most higher-level firmware resources.
