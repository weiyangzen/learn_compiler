# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/task_local_data.h

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/task_local_data.h`
- Purpose: userspace support library for task-local data backed by a BPF map, with static or dynamic key creation and lazy per-thread storage allocation.
- Important symbols/configuration: options `TLD_FREE_DATA_ON_THREAD_EXIT`, `TLD_DYN_DATA_SIZE`, `TLD_NAME_LEN`, `TLD_DONT_ROUND_UP_DATA_SIZE`; key/data metadata types `tld_key_t`, `tld_meta_u`, `tld_data_u`, `tld_map_value`; APIs `TLD_DEFINE_KEY`, `tld_create_key()`, `tld_get_data()`, `tld_free()`.
- Dependencies: atomics, `aligned_alloc`, `pidfd_open`, pthread TLS destructor optional path, and `bpf_map_update_elem()` to publish per-thread storage to the kernel.
- Integration role: bridges user threads and a BPF task-local-storage/uptr map by allocating aligned local memory and exposing offsets that BPF can match by name.
- Risks/study notes: intentionally weak globals allow multiple TUs but comments discourage inconsistent option sets; `tld_free()` frees local memory but visible code does not delete the corresponding BPF map entry; key creation is lock-free and relies on busy-waiting until metadata size becomes nonzero.
