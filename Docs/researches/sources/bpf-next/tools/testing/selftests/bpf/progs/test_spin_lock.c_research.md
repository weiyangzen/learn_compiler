# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_spin_lock.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_spin_lock.c`
- Purpose/integration: positive spin-lock coverage for hash-map values, cgroup local storage, array-map values, and control-flow around global `.data` locks and subprogram calls.
- Key symbols/deps/risks: `hmap`, `cls_map`, `vqueue`, `lockA`, and programs `bpf_spin_lock_test`, `lock_static_subprog_*`; the first exercises runtime locking and a credit-based virtual queue. Later `tc` programs are verifier-focused lock/subprog patterns; incorrect lock pairing is intentional in neighboring negative tests, not here.
