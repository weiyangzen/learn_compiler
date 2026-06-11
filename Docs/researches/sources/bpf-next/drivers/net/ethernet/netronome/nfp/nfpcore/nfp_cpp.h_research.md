# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_cpp.h

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_cpp.h`
- Purpose: primary public interface for low-level CPP access, including IDs, interfaces, areas, explicit transactions, mutexes, and operation hooks.
- Important symbols/configuration: CPP ID pack/unpack helpers; interface ID helpers and channel/type constants; `struct nfp_cpp_operations` vtable; opaque types for `nfp_cpp`, `nfp_cpp_area`, `nfp_cpp_explicit`, `nfp_cpp_mutex`; public read/write/map/mutex APIs; `NFP_CPP_ACTION_RW` wildcard semantics.
- Dependencies/integration: every nfpcore transport and higher-level subsystem depends on this contract. The operations struct is the key integration point between transport implementations like PCIe and common helpers like `nfp_cpp_read()`.
- Risks: the header exposes subtle semantics such as action wildcards, area acquisition rules, and explicit signal modes; misuse can lead to width/alignment bugs or locking issues.
- Study notes: treat this as the top-level API map, then follow into `nfp_cppcore.c` for common behavior and transport-specific files for actual I/O.
