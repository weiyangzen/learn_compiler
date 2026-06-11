# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_fetch.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_fetch.c`
- Purpose: broad fetch-atomic verifier coverage: pointer-leakage scenarios plus a macro-generated matrix of fetch operations across source/destination registers.
- Important symbols/config: first four tests use map FDs, stack stores, and `BPF_AND | BPF_FETCH` to verify leakage handling via stack and return value; `__ATOMIC_FETCH_OP_TEST` expands cases for `ADD`, `AND`, `OR`, `XOR`, and `XCHG` across several register combinations.
- Dependencies/integration: depends on harness fixups such as `.fixup_map_array_48b`.
- Risks: some failures are verifier size/provenance failures rather than arithmetic failures, especially the 32-bit pointer-fill cases. Macro-generated case names have a small typo (`src=#dst_reg`) but the semantic coverage is clear.
- Study notes: this file is useful for cross-checking register-allocation invariants across atomic fetch forms.
