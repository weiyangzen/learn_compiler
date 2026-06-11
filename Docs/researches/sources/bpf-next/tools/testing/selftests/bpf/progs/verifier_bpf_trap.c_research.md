# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bpf_trap.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bpf_trap.c`
- Purpose: tests verifier handling of `__bpf_trap()` in reachable vs dead code.
- Important symbols/config: `bpf_trap_with_simple_c`, `bpf_trap_at_func_end`, `dead_bpf_trap_in_middle`, `live_bpf_trap_in_middle`; the disabled `__builtin_trap` case is gated by `#if __clang_major__ >= 21 && 0`.
- Dependencies/integration: uses tracing metadata macros from `bpf_misc.h`; `SEC("socket")` provides a simple program type for control-flow validation.
- Risks/study notes: reachable trap sites are expected to fail with the verifier’s “unexpected __bpf_trap()...” diagnostic, while dead-code traps must not poison validation. Good file for studying interaction between CFG pruning and trap semantics.
