# Research: sources/bpf-next/tools/testing/selftests/bpf/test_lru_map.c

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_lru_map.c`
- **Purpose:** Userspace stress/behavior test suite for LRU hash and LRU percpu hash maps, including common vs per-CPU LRU modes.
- **Key symbols/config:** `create_map()`, verifier-assisted `bpf_map_lookup_elem_with_ref_bit()` to set ref bits from datapath context, equality/subset helpers, and sanity cases `test_lru_sanity0..8`.
- **Dependencies/integration/risk notes:** Uses libbpf map/prog APIs plus an inline-loaded cls program to exercise lookup-side ref-bit semantics unavailable through plain syscalls. The tests model eviction, active/inactive rotation, deletion, singleton behavior across CPUs, and syscall-vs-datapath reference differences; they are highly implementation-aware and thus valuable for understanding kernel LRU map semantics.
