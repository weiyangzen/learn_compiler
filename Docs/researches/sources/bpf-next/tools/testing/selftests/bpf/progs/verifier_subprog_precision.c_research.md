# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_subprog_precision.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_subprog_precision.c`
- Purpose: verifier regression suite for precision backtracking across static/global subprogram calls, callback frames, stack spills, aliased stack slots, and tail calls.
- Key symbols: `.data.vals` test array; minimal helpers `identity_subprog`, `global_identity_subprog`, `callback_subprog`; many `SEC("?raw_tp")` programs annotated with `__success/__failure`, `__msg`, `__log_level`, and sometimes `BPF_F_TEST_STATE_FREQ` to assert exact verifier trace behavior.
- Dependencies/integration: relies on `bpf_misc.h` test annotations, inline BPF asm, `bpf_loop`, `bpf_tail_call`, `bpf_get_prandom_u32`, and `BPF_MOVSX64_REG` encodings from `filter.h`; exercises verifier internals rather than runtime semantics.
- Risks/study notes: tightly coupled to verifier log strings and call-frame topology, so even benign verifier refactors can break tests; useful for studying where precision should stop propagating (`global` callees, callbacks, tail calls) and how stack-slot precision is tracked through aliases.
