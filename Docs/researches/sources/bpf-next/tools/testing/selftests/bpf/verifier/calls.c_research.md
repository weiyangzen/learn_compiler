# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/calls.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/calls.c`
- Purpose: very broad verifier coverage for subprogram calls, kfunc calls, stack-depth accounting, pointer/refcount rules across frames, map-value passing, packet-pointer provenance, and pruning correctness.
- Important symbols/config: mixes raw subprog calls (`src_reg=1`), pseudo-kfunc calls (`BPF_PSEUDO_KFUNC_CALL`), map fixups, acquire/release style kfunc tests, cross-frame stack passing, call-depth overflow, recursive-call detection, and liveness/pruning edge cases. Many cases use harness fields like `.fixup_kfunc_btf_id`, `.fixup_map_hash_*`, `.flags`, and program-type overrides.
- Dependencies/integration: deeply tied to verifier internals and harness machinery; not standalone code. Also depends on visible kernel structs like `__sk_buff` and helper IDs.
- Risks: dense file with many overlapping verifier concepts; error strings often reflect the first failing rule rather than the “logical” one. It is easy to misread pointer/null-state and caller/callee stack ownership transitions without tracing each register.
- Study notes: this is the main corpus for verifier interprocedural reasoning. Study by theme: kfunc typing, subprog control flow, stack depth, then pointer/map-value propagation.
