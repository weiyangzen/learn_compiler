# Research: sources/bpf-next/kernel/bpf/bpf_lru_list.c

Source group: `group-003899-0c333a2e6bfa`
Grouped report: `Docs/researches/groups/group-003899-0c333a2e6bfa_research.md`

## `sources/bpf-next/kernel/bpf/bpf_lru_list.c`
- Purpose: implements the runtime behavior of `struct bpf_lru`, including active/inactive/free list rotation, shrinking/eviction, per-CPU vs common LRU modes, and local pending/free staging for the common LRU path.
- Important symbols/configuration: `LOCAL_FREE_TARGET`, `PERCPU_FREE_TARGET`, `LOCAL_NR_SCANS`, `PERCPU_NR_SCANS` control refill and scan limits; `__bpf_lru_node_move*()` are the core state-transition helpers; `__bpf_lru_list_rotate_*()` and `__bpf_lru_list_shrink*()` embody the eviction policy; `bpf_lru_pop_free()` / `bpf_lru_push_free()` are the public allocation/free entry points; `bpf_lru_init()` selects per-CPU or common mode and installs `del_from_htab`.
- Dependencies: relies on Linux list primitives, raw spinlocks, per-CPU allocation helpers, CPU iteration/masks, and a caller-supplied `del_from_htab()` callback to remove an element from its backing hash table before recycling a node.
- Integration role: this file is the allocator/reclaimer behind BPF map implementations that embed `struct bpf_lru_node` in elements. The common-LRU mode uses per-CPU local free/pending lists to reduce contention, while the per-CPU mode keeps full LRUs per CPU.
- Risks: correctness depends on `node->type`, `node->cpu`, and `next_inactive_rotation` staying coherent across moves; forced shrink ignores the ref bit and can evict recently used entries if no clean victim is available; `hash_offset` is used via raw pointer arithmetic and assumes the embedding object layout is correct; lock coverage differs between local lists and global/per-CPU LRUs, so misuse by callers would be hard to diagnose.
- Study notes: the common path is two-tiered: local pending/free lists front a shared LRU list. New allocations usually come from local free, refill from the global free list, then from shrink, and finally from stealing other CPUs’ local nodes. Reference-bit handling is intentionally lightweight: `ref` only influences rotation/shrink, not hard ownership.
