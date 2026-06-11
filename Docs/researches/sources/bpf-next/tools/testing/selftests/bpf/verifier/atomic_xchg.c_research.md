# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_xchg.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_xchg.c`
- Purpose: smoke tests for atomic exchange (`BPF_XCHG`) in 64-bit and 32-bit widths.
- Important symbols/config: each case stores a stack value, exchanges with immediate `4`, then checks returned old value and final stored value.
- Dependencies/integration: simple harness fragment.
- Risks/study notes: minimal semantic baseline for exchange before more complex fetch/cmpxchg cases.
