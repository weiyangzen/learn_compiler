# Research: sources/bpf-next/kernel/bpf/bpf_lru_list.h

Source group: `group-003899-0c333a2e6bfa`
Grouped report: `Docs/researches/groups/group-003899-0c333a2e6bfa_research.md`

## `sources/bpf-next/kernel/bpf/bpf_lru_list.h`
- Purpose: declares the data structures and public API for the BPF LRU subsystem implemented in `bpf_lru_list.c`.
- Important symbols/configuration: `enum bpf_lru_list_type` defines global states (`ACTIVE`, `INACTIVE`, `FREE`) plus local-list states (`LOCAL_FREE`, `LOCAL_PENDING`); `struct bpf_lru_node` is the per-element embedded metadata (`list`, `cpu`, `type`, `ref`); `struct bpf_lru_list`, `struct bpf_lru_locallist`, `struct bpf_common_lru`, and `struct bpf_lru` describe the two supported operating modes.
- Dependencies: uses Linux `list_head`, cacheline alignment, and raw spinlock types. The API requires a `del_from_htab_func` callback supplied by the embedding map implementation.
- Integration role: this header is the contract between generic LRU machinery and BPF map code that stores/looks up entries and decides how an element is removed from the hash table before reuse.
- Risks: `struct bpf_lru` exposes low-level fields like `hash_offset`, `target_free`, and `nr_scans`, so misuse outside the intended init/populate APIs could break invariants; `bpf_lru_node_set_ref()` is lockless and only toggles a byte flag, so its semantics are intentionally advisory rather than exact.
- Study notes: counts only cover active/inactive (`NR_BPF_LRU_LIST_COUNT == 2`), not free/local states. That is why free-list movement updates node type without always affecting `counts[]`.
