# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_local_storage_create.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_local_storage_create.c`
- Purpose: measures cost of creating BPF local storage objects on either sockets or tasks, in configurable batches.
- Important symbols: CLI args `--batch-size` and `--storage-type`, globals `storage_type`, `batch_sz`, `create_owner_errs`, per-thread buffers in `struct thread`, `sk_producer()`, `task_producer()`, and `bench_local_storage_create`.
- Dependencies/integration: uses `bench_local_storage_create.skel.h`; attaches either `socket_post_create` or `sched_process_fork` depending on storage type; counts BPF-side creations via `skel->bss->create_cnts`.
- Risks/study notes: socket mode repeatedly opens/closes UDP sockets; task mode repeatedly creates and joins pthreads. Memory allocated in `setup()` is per benchmark lifetime. Error accounting is split between userspace owner failures and BPF-side `create_errs`.
