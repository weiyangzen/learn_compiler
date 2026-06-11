# Research: sources/bpf-next/arch/sparc/net/bpf_jit_64.h

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/net/bpf_jit_64.h`
Purpose: minimal register-number definitions for the sparc64 eBPF JIT emitter. Important symbols: full SPARC register encoding constants (`G*`, `O*`, `L*`, `I*`, `FP`, `I7`). Dependencies/integration: used by `bpf_jit_comp_64.c` to encode instructions and map BPF virtual registers. Risk/study note: unlike 32-bit, semantic mapping lives in the C file, so this header is pure encoding support.
