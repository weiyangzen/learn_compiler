# Research: sources/bpf-next/kernel/bpf/arraymap.c

Source group: `group-003898-fd943bc7291b`
Grouped report: `Docs/researches/groups/group-003898-fd943bc7291b_research.md`

## `sources/bpf-next/kernel/bpf/arraymap.c`
- Purpose: implements classic array-family BPF maps plus several array-backed specializations: plain array, percpu array, prog array, perf-event array, cgroup array, and array-of-maps.
- Important symbols: `array_map_alloc_check()/array_map_alloc()`, `array_map_lookup_elem()`, `array_map_update_elem()`, JIT helpers `array_map_gen_lookup()` and `percpu_array_map_gen_lookup()`, iterator plumbing, and multiple `bpf_map_ops` tables.
- Key behaviors: index masking/speculation handling via `index_mask` and `bypass_spec_v1`; optional `BPF_F_MMAPABLE` vmalloc layout; percpu values stored as per-entry percpu pointers; prog arrays maintain poke-tracking for tail-call JIT patching.
- Dependencies: generic map helpers, BTF validation/printing, percpu allocators, perf-event and cgroup ref APIs, map-in-map metadata, SHA-256 hashing for `array_map_get_hash()`.
- Integration role: foundational map implementations used by syscall API, verifier-generated direct lookup code, iterators, tail calls, perf integration, and inner-map composition.
- Risks: special-map variants have distinct lifetime/refcount rules for stored pointers; `prog_array_map_poke_run()` must coordinate with JIT patch tables under mutex; mmapable arrays rely on page-aligned layout assumptions; percpu copy/update paths assume caller-provided buffer sizing conventions.
- Study notes: treat this as several related implementations sharing storage math and key handling, rather than one uniform map.
