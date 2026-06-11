# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_runtime_jit.c

Source group: `group-004601-16061e99738c`
Grouped report: `Docs/researches/groups/group-004601-16061e99738c_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_runtime_jit.c`
Purpose: runtime/JIT validation of `bpf_tail_call` behavior, including bounds, empty slots, loops, branch merges, map identity, and 32-bit truncation semantics. Important symbols: two `PROG_ARRAY` maps, auxiliary dummy programs returning `42/24/41`, and many single-purpose socket programs with explicit expected retval/unpriv differences. Dependencies/integration: depends on tail-call runtime semantics and unprivileged verifier rewrites; this is more JIT/runtime validation than pure static-verifier testing. Risks/study notes: map pointer identity is part of safety (`tail_call abusing map_ptr`), and the `>32bit` index case intentionally diverges between privileged and unprivileged behavior.
