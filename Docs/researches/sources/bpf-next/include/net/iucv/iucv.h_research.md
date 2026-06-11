# Research: sources/bpf-next/include/net/iucv/iucv.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/iucv/iucv.h`
Base s390 IUCV transport API: option flags, DMA-address array format, path/message structs, handler callback vector, allocation helpers, full path/message verb prototypes, and a pluggable `iucv_interface`. Dependencies are Linux device/bus, DMA types, slabs, and s390-specific debug/types; integration role is the low-level CP/IUCV abstraction consumed by AF_IUCV and possibly other kernel clients. Risks are ABI sensitivity (`__packed` message format, fixed-size user/system data fields), asynchronous callback ordering, and the split between direct functions and the exported `iucv_if` indirection; study handler callback semantics and path/message ownership first.
