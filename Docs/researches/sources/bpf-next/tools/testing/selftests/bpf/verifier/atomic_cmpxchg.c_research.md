# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_cmpxchg.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_cmpxchg.c`
- Purpose: verifier coverage for `BPF_CMPXCHG` in 64-bit and 32-bit modes, plus pointer-leakage and register-initialization edge cases.
- Important symbols/config: smoke tests validate compare-fail and compare-success paths; negative tests cover uninitialized source reg, width mismatch, zero-extension of 32-bit results, and use of pointer-like values in `R0` across privileged/unprivileged modes.
- Dependencies/integration: initializer fragment for verifier harness with `.errstr`, `.result_unpriv`, and flags like `F_NEEDS_EFFICIENT_UNALIGNED_ACCESS`.
- Risks: many cases encode verifier pointer-provenance rules, not just atomic semantics. The unprivileged failures around “R0 leaks addr into mem” are easy to misread unless you track pointer-valued stack contents carefully.
- Study notes: strong file for understanding `cmpxchg`’s special register convention: compare value comes from `R0`, old value is returned in `R0`.
