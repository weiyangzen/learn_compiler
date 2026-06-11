# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/uprobe_multi_test.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/uprobe_multi_test.c`
- Purpose: extensive coverage for uprobe multi-attach APIs, pid filtering, session mode, consumer interactions, USDT-over-uprobe attach, verifier tests, and attach/detach benchmarks.
- Important symbols: trigger functions `uprobe_multi_func_{1,2,3}()`, child/thread orchestration (`spawn_child*`, `kick_child()`), core validators `uprobe_multi_test_run()`, `__test_attach_api()`, `__test_link_api()`, consumer stress helpers, and session/cookie test entry points.
- Dependencies: many skeletons (`uprobe_multi`, `bench`, `usdt`, `consumers`, `pid_filter`, `session*`, `verifier`), ELF symbol resolution helpers, `../sdt.h`, pthreads, fork/clone.
- Integration role: this is the main user-space exerciser for the newer multi-uprobe APIs and semantics, including mixed entry/return/session consumers on shared kernel uprobe state.
- Risks: very stateful and concurrency-heavy. Some subtests depend on precise symbol offsets, trap/ref-counter error behavior, or timing around child coordination.
- Study notes: separate the file into themes: attach API coverage, raw `bpf_link_create` coverage, consumer-state matrix testing, pid-filter scenarios, session/cookie semantics, then benchmarks.
