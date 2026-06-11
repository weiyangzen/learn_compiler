# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_iter.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_iter.c`
- Purpose: large coverage suite for BPF iterators across kernel object types, task-scoped filters, map iterators, storage iterators, file-backed iterators, pinned iterators, and seq_file overflow behavior.
- Important symbols: generic helpers `do_dummy_read_opts()`, `do_read_map_iter_fd()`, `read_fd_into_buffer()`, then many focused tests like `test_task_tid()`, `test_task_sleepable()`, `test_task_btf()`, `test_overflow()`, `test_bpf_hash_map()`, `test_bpf_sk_storage_map()`, `test_task_vma_offset()`.
- Dependencies/config: many generated skeletons, pthreads, fork/wait, pidfd, iterator link info structs, RCU synchronization helpers, networking/socket creation, and BPF map iteration UAPIs. Several tests intentionally destroy link/object state before continuing to read from iterator FDs.
- Integration role: this is a central integration test for iterator attach/filter/create/read semantics and for special iterator-backed map/storage lifetimes.
- Risks/study notes: extremely environment-sensitive and broad. Some checks compare iterator output with `/proc/<pid>/maps`; others rely on task/thread counts, seq restart semantics, or double-`kern_sync_rcu()` cleanup timing. When studying, separate “attach/filter correctness” from “resource lifetime” and “seq_file overflow/restart” cases.
