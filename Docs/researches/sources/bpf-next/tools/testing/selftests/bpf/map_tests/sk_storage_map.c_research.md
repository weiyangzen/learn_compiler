# Research: sources/bpf-next/tools/testing/selftests/bpf/map_tests/sk_storage_map.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/map_tests/sk_storage_map.c`
Comprehensive userspace test for `BPF_MAP_TYPE_SK_STORAGE`, covering basic semantics plus stress on map destruction and concurrent update/delete. Important pieces are handcrafted BTF generation (`load_btf()`), storage map creation, thread coordination around `sk_storage_map`, and basic locked value update/lookup checks using `BPF_F_LOCK`. Dependencies include sockets, pthreads, BTF load APIs, and environment-variable tuning knobs. Risks/study notes: stress tests are race-heavy and judged mainly by absence of unexpected errors; custom BTF IDs are manually encoded, so layout mistakes would invalidate the entire test.
