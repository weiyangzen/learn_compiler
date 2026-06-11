# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_xor.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_xor.c`
- Purpose: `BPF_ATOMIC_XOR` coverage with and without fetch, including 32-bit mode.
- Important symbols/config: same structure as `atomic_or`/`atomic_and`, with explicit checks for value `0x101` and source-register/R0 preservation.
- Dependencies/integration: verifier harness fragment.
- Risks/study notes: comments explicitly tie one check to fear of x86 JIT clobbering.
