# Research: sources/bpf-next/include/uapi/linux/prctl.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/prctl.h`
- Purpose/integration: massive prctl operation-number registry and related payload struct definitions used directly by the `prctl(2)` syscall.
- Key symbols/deps: depends on `linux/types.h`; defines operation IDs from classic process naming/dumpability to recent controls for speculation, tagged addresses, SUD, arm64 SVE/SME, RISC-V vector state, shadow stacks, futex hash, and CFI; the main payload struct here is `struct prctl_mm_map`.
- Risks/study notes: this file is append-heavy and ABI-stable by numeric opcode; many operations overload argument positions with op-specific bitmasks, so correctness depends on pairing the right constants and argument shapes; architecture-specific sections coexist in the same namespace.
