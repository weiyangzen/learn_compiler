# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_map_in_map.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_map_in_map.c`
Exercises map-in-map lookup semantics, nullability, state pruning, and inner-map pointer stability, with an extra ringbuf-in-map reference-tracking case in C. Important symbols are `map_in_map`, `rb_in_map`, the nested `bpf_map_lookup_elem()` sequences, and the C helpers `__rb_event_reserve()` / `__rb_event_submit()` that ensure an inner ringbuf pointer is treated as non-null once checked. Integration role is verifier coverage for inner-map pointer types and reference-based helpers; risk is confusion between outer map values, inner map pointers, and nullable lookups.
