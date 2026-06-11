# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-arm64-bits.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-arm64-bits.h`
- Purpose: AArch64 primitive implementations for the same rseq operations as other backends, using more factored helper macros than ARM32.
- Important symbols: template-generated inline functions; uses `RSEQ_ASM_OP_CMPEQ`, `RSEQ_ASM_OP_R_LOAD`, `RSEQ_ASM_OP_FINAL_STORE[_RELEASE]`, `RSEQ_ASM_OP_R_BAD_MEMCPY`.
- Dependencies/integration: included by `rseq-arm64.h` under multiple template combinations. Reads current CPU/cid from `rseq_get_abi()->...` through `Qo` memory constraints.
- Risks: relies on helper macros choosing correct temporary registers and on release variants using release-store primitives. `BAD_MEMCPY` is bytewise and intentionally not optimized.
- Study notes: cleaner than some other backends because most instruction idioms are centralized in `rseq-arm64.h`; useful as a reference for the abstract primitive flow.
