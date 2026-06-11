# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/freplace_attach_probe.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/freplace_attach_probe.c`
Purpose: freplace target for a probe handler that exercises hash-map spin-lock access. Important symbols are `hash_map`, `struct hmap_elem`, and `new_handle_kprobe()` updating `var[0]` under `bpf_spin_lock()`; integration is attachment/probe replacement coverage with lock-capable map values.
