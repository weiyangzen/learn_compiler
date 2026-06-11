# Research: sources/bpf-next/tools/testing/selftests/bpf/libarena/include/bpf_arena_common.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/include/bpf_arena_common.h`
- Purpose: foundational address-space and arena-allocation compatibility header shared by BPF and userspace builds.
- Important symbols: `__arena`, `__arena_global`, `cast_kern`, `cast_user`, `arena_container_of`, `arena_base()`, weak declarations for `bpf_arena_alloc_pages/reserve_pages/free_pages`, and the userspace fallback `arena[1]`.
- Dependencies/integration: used by the other arena headers; behavior changes sharply under `__BPF__` and depending on `__BPF_FEATURE_ADDR_SPACE_CAST`.
- Risks/study notes: address-space annotations and cast behavior are central to correctness. When the compiler lacks direct address-space-cast support, the header falls back to inline-asm-based casts via `bpf_addr_space_cast`.
