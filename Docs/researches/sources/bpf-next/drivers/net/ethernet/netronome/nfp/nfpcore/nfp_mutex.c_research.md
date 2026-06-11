# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_mutex.c

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_mutex.c`
- Purpose: distributed mutex implementation on top of MU atomic operations.
- Important symbols/configuration: lock word format encodes owner interface in upper 16 bits and `0x000f` locked marker in lower 16 bits; `nfp_cpp_mutex_init()`, `alloc()`, `trylock()`, `lock()`, `unlock()`, `reclaim()` implement setup and recursive ownership tracking via `depth`.
- Dependencies/integration: uses CPP atomic read/write/test-set operations against MU target only; interface ID from `nfp_cpp_interface()` is used as lock owner.
- Risks: valid only for MU target and 64-bit aligned addresses. Busy waiting is sleep-based rather than waitqueue-based because lockers may live on other CPUs/endpoints. Corrupted key or lock words produce permission/access errors rather than automatic recovery.
- Study notes: this lock primitive underpins the resource table and any cross-endpoint exclusion.
