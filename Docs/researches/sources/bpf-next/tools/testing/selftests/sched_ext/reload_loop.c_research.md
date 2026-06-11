# Research: sources/bpf-next/tools/testing/selftests/sched_ext/reload_loop.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/reload_loop.c`
Purpose: concurrency stress test for repeated scheduler attach/detach using the `maximal` skeleton from two threads. Key symbols: global `skel`, `threads[2]`, `do_reload_loop()` performing 1024 attach/destroy iterations, `force_exit` for cleanup. Dependencies/integration: reuses already-loaded maximal scheduler; no BPF file of its own because it piggybacks on `maximal.bpf.c`. Risks/study notes: tests control-plane race robustness rather than scheduler semantics; shared global skeleton means libbpf/kernel attach paths are the main target.
