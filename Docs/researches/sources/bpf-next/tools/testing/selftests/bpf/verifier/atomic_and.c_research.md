# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_and.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_and.c`
- Purpose: verifier/JIT test-case table fragment covering `BPF_ATOMIC_AND` semantics with and without `BPF_FETCH`, for 64-bit and 32-bit widths.
- Important symbols/config: uses `BPF_ATOMIC_OP`, `BPF_ST_MEM`, `BPF_LDX_MEM`, and jump assertions over stack-resident values. Cases explicitly check source-register clobbering rules and one case preserves `R0` to guard against an x86 JIT regression.
- Dependencies/integration: not standalone C; these initializer blocks plug into a larger verifier test harness that interprets `.insns`, `.result`, and optional metadata.
- Risks/study notes: demonstrates that non-fetch atomic ops must leave source reg intact, while fetch forms return old value in the source reg and should zero-extend correctly in 32-bit mode.
