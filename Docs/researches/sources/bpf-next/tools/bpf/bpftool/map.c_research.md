# Research: sources/bpf-next/tools/bpf/bpftool/map.c

Source group: `group-004416-f0bda6c0f992`
Grouped report: `Docs/researches/groups/group-004416-f0bda6c0f992_research.md`

## `sources/bpf-next/tools/bpf/bpftool/map.c`
- Purpose: implements `bpftool map` operations for listing/showing maps, dumping entries, lookup/update/delete/getnext, pinning, creating maps, queue/stack operations, and freezing maps.
- Important symbols: map-type predicates (`map_is_per_cpu`, `map_is_map_of_maps`, `map_is_map_of_progs`), parsing helpers (`parse_bytes`, `parse_elem`, `alloc_key_value`), output helpers (`print_entry_*`, `show_map_close_*`), and command handlers (`do_show`, `do_dump`, `do_lookup`, `do_update`, `do_create`, etc.).
- Dependencies: libbpf map APIs, BTF dumper hooks from `main.h`, `hashmap` for pinned-path enrichment, and `map_perf_ring.c` via `do_event_pipe`.
- Integration role: one of the largest bpftool front ends, combining generic map metadata introspection with typed/raw element access and BTF-aware formatting.
- Risks: per-CPU value handling requires replicated/aligned buffers and is easy to misuse; parsing for map-of-maps and prog arrays opens subordinate FDs that must be closed carefully; plain-text BTF formatting depends on creating a temporary JSON writer; behavior differs for read-only vs update/open flags.
- Study notes: `parse_elem()` is the key recursive parser for most CRUD commands; `map_dump()` shows the raw-vs-BTF display split clearly.
