# Research: sources/bpf-next/include/linux/libnvdimm.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/libnvdimm.h`
Public kernel header for the libnvdimm subsystem. It defines bad-range tracking, bus/region/command descriptors, interleave-set metadata, security and firmware activation ops, region flags, helper APIs for registering buses/DIMMs/regions, issuing ND commands, flush/persistency helpers, and pmem cache-flush abstractions.

Dependencies span I/O mapping, resources, UUIDs, device model, and optional arch pmem APIs. Integration role is the core contract between platform NVDIMM providers and generic namespace/region management; risks are broad but visible here around security state transitions, persistency semantics (`ND_REGION_PERSIST_*`, `ARCH_MEMREMAP_PMEM`), and provider callbacks that must match command/region topology precisely.
