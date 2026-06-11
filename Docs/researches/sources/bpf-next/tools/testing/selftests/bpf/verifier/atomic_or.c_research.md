# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_or.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_or.c`
- Purpose: `BPF_ATOMIC_OR` semantic tests mirroring the `atomic_and` structure.
- Important symbols/config: covers non-fetch source preservation, fetch-old-value semantics, 32-bit zero-extension, and `R0` preservation to catch JIT clobbering.
- Dependencies/integration: verifier harness fragment.
- Risks/study notes: useful pair with `atomic_and.c` to see consistent atomic-op contract across operators.
