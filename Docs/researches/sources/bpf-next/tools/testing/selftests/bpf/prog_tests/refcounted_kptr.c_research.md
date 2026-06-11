# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/refcounted_kptr.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/refcounted_kptr.c`
- Purpose: drives both generated and explicit tests for refcounted kptr behavior, including wrong-owner removals and per-CPU hash refcount leak detection.
- Key symbols/config: `RUN_TESTS(refcounted_kptr[_fail])`; `test_refcounted_kptr_wrong_owner()` runs three named programs and expects success return paths; `test_percpu_hash_refcounted_kptr_refcount_leak()` updates `percpu_hash`, runs a leak-inducing program, rewrites the element, then checks leak state with another program.
- Dependencies/integration: `refcounted_kptr.skel.h`, `network_helpers.h`, per-CPU value sizing via `libbpf_num_possible_cpus()`.
- Risks/study notes: explicit per-CPU map buffer sizing is important; return values `2` and `1` are BPF-defined result codes rather than generic errors.
