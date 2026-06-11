# Research: sources/bpf-next/tools/testing/memblock/linux/mmzone.h

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/memblock/linux/mmzone.h`
Purpose: reduced `mmzone` model for the simulator. Important symbols: `for_each_online_pgdat`, `enum zone_type`, pageblock constants, `struct zone`, and `pg_data_t` with `node_zones`.

Dependencies include atomics and memory hotplug stubs. Integration role is providing just enough zone/pgdat structure for memblock accounting APIs to compile. Risk/study note: there is only `__MAX_NR_ZONES`; any code expecting specific zone indices or richer pgdat fields is out of scope.
