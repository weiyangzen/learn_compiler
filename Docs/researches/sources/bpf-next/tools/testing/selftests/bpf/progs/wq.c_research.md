# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/wq.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/wq.c`
- Purpose: positive workqueue-kfunc coverage across array/hash/LRU maps and sleepable/non-sleepable callbacks.
- Key symbols: map value structs embedding `struct bpf_wq`; helper wrappers `test_elem_callback` and `test_hmap_elem_callback`; callbacks `wq_callback` and `wq_cb_sleepable`; globals `ok`/`ok_sleepable`.
- Dependencies/integration: `bpf_experimental.h` workqueue kfuncs (`bpf_wq_init`, `bpf_wq_set_callback`, `bpf_wq_start`) plus test module kfuncs from `bpf_testmod_kfunc.h`.
- Risks/study notes: map value layout matters because `bpf_wq` must live at a verifier-known constant offset; `test_map_no_btf` is a targeted negative-ish runtime path for missing map/BTF expectations.
