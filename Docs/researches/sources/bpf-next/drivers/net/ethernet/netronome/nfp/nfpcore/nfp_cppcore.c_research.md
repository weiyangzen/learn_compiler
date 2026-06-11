# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_cppcore.c

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_cppcore.c`
- Purpose: shared implementation of the generic CPP object, area lifetime, hot area cache, XPB helpers, and explicit-operation wrappers.
- Important symbols/configuration: `struct nfp_cpp` stores transport ops/private state, model/interface/serial, IMB mapping table, MU locality info, resource tracking, waitqueue, and area cache; `nfp_cpp_area_*()` manages allocation/acquire/release and refcounting; `area_cache_get()/put()` implement reusable mapped windows; `nfp_cpp_from_operations()` probes interface, serial, model, IMB table, and initializes the device object.
- Dependencies/integration: calls transport callbacks from `struct nfp_cpp_operations`; uses `nfp_target_cpp()` and model autodetect paths indirectly; higher layers route all generic reads/writes through this file.
- Risks: area lifetime uses both atomic refcounts and `kref`, so leaks or double releases would be hard to debug. Cache reinitialization mutates an existing area in place, which is efficient but stateful. `nfp_cpp_from_operations()` assumes the transport can already perform enough access to read model and IMB state.
- Study notes: this file defines the generic execution model; understanding its cache and area semantics is important before reading consumers like resource, rtsym, or NSP code.
