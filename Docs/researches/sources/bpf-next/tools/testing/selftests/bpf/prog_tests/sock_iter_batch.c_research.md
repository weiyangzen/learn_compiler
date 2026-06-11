# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_iter_batch.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_iter_batch.c`
- Purpose: stresses batched socket iterator resume logic when sockets are removed, added, destroyed, or when batches must be reallocated.
- Important symbols/configuration: `struct iter_out` and `struct sock_count` track iterator output by cookie; helpers like `remove_seen`, `remove_unseen`, `remove_all`, `add_some`, and `force_realloc` model different mid-iteration topology changes; `resume_tests[]` defines the scenario matrix.
- Dependencies: `sock_iter_batch.skel.h`, `network_helpers.h`, iterator attach/create APIs, reuseport server creation, optional child netns plus `tcp_child_ehash_entries` sysctl tuning, and socket cookies.
- Integration role: high-value regression test for iterator correctness under concurrent socket-set mutation for both listening and established sockets.
- Risks: complex state machine with many moving parts; correctness depends on bucket ordering, cookie tracking, and kernel hash table behavior, making it sensitive to implementation changes.
- Study notes: the file separates simple two-bucket batch reads in `do_test()` from much more realistic resume/mutation tests in `do_resume_test()`.
