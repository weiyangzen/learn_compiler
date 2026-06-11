# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/lru_gen_util.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/lru_gen_util.c`
- Purpose: helper library for parsing multigenerational LRU memcg stats and issuing aging commands through the kernel’s debugfs interface.
- Key symbols: `struct memcg_stats_parse_context`, the three parse-state handlers, `lru_gen_read_memcg_stats()`, `lru_gen_do_aging()`, `lru_gen_find_generation()`, `lru_gen_usable()`.
- Dependencies/integration: consumes `LRU_GEN_DEBUGFS` / `LRU_GEN_ENABLED_PATH` and fills `struct memcg_stats` / `struct node_stats` / `struct generation_stats` defined in the header. It is library code for memory-reclaim-related selftests, not KVM-specific execution.
- Risks/study notes: parser correctness depends on the exact debugfs text layout. It uses a re-dispatch loop with `ctx.consumed` to handle section transitions without losing lines; that is the main behavior to understand when modifying it.
