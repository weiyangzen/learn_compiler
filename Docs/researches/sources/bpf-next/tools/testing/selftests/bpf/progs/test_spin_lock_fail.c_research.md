# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_spin_lock_fail.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_spin_lock_fail.c`
- Purpose/integration: negative verifier suite for lock identity, lock provenance, and disallowed calls from locked regions.
- Key symbols/deps/risks: `array_map`, `map_of_maps`, global locks `lockA/lockB`, `CHECK(...)` macro-generated programs, and sleepable/global subprogram call cases under `SEC("?tc")`/`SEC("?syscall")`. These programs are meant to be rejected; they deliberately mix lock/unlock on different objects, use kptr/map/global lock sources, and call helpers or globals that violate verifier rules.
