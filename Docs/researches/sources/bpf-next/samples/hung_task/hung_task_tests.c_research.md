# Research: sources/bpf-next/samples/hung_task/hung_task_tests.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/hung_task/hung_task_tests.c`
- Purpose: debugfs-based sample for provoking hung-task reports under mutex, semaphore, and rwsem contention.
- Key symbols: one debugfs file per lock scenario (`mutex`, `semaphore`, `rw_semaphore_read`, `rw_semaphore_write`); each `.read` handler acquires a lock, sleeps for `256` seconds, then returns `dummy_string`.
- Dependencies/integration: uses `debugfs_create_dir/file`, `simple_read_from_buffer`, and core locking primitives.
- Risks/study notes: intentionally dangerous; concurrent readers can freeze or panic a test system; the mutex path uses `guard(mutex)(&dummy_mutex)`, which is a newer scope-based locking pattern worth noting.
