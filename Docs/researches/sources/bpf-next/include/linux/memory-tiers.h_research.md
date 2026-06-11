# Research: sources/bpf-next/include/linux/memory-tiers.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/memory-tiers.h`
Declares the NUMA memory-tier abstraction used for demotion/promotion and abstract performance grouping. Key symbols are tier chunk constants, `MEMTIER_ADISTANCE_DRAM`, `struct memory_dev_type`, and APIs for allocating memory types, computing abstract distance, registering alternative algorithms, default DRAM performance, and demotion-target queries.
Most behavior is under `CONFIG_NUMA`, with extra demotion helpers behind `CONFIG_NUMA_MIGRATION`; otherwise the header collapses to inert stubs. Integration role is MM/NUMA policy support; risk lies in config-dependent no-op behavior and the fact that “distance” is an abstract tiering metric, not raw latency/bandwidth.
