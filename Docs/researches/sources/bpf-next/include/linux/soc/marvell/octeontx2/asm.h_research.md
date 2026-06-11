# Research: sources/bpf-next/include/linux/soc/marvell/octeontx2/asm.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/marvell/octeontx2/asm.h`
- Purpose: architecture-specific atomic/LMT helper macros for Marvell OcteonTX2/CN10K on arm64.
- Important symbols: `otx2_lmt_flush()`, `cn10k_lmt_flush()`, and `otx2_atomic64_fetch_add()`, each implemented with inline LSE assembly.
- Dependencies/integration: only active on `CONFIG_ARM64`; non-arm64 builds get inert fallback macros/expressions.
- Risks/study notes: these helpers are tightly coupled to specific instruction semantics (`ldeor`, `steorl`, `ldadda`) and memory-ordering expectations. Fallback macros are compile-only shims, not functional emulation.
