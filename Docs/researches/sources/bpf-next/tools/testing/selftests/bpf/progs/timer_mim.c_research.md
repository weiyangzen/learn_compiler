# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/timer_mim.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer_mim.c`
Purpose: timer-in-map-in-map coverage, proving callbacks can operate on timers stored in an inner map retrieved from an outer array-of-maps. Important symbols: inner hash map `inner_htab`, outer map `outer_arr`, callbacks `timer_cb1/2`, and counters `err`, `ok`, `cnt`. Dependencies/integration: `fentry/bpf_fentry_test1` retrieves the inner map with `bpf_map_lookup_elem(&outer_arr, ...)`, inserts an element, initializes its embedded timer, and alternates callbacks. Risks/study: good file for map-in-map pointer provenance; callback validates `map` and `key` by doing a lookup with callback arguments.
