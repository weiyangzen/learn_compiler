# Research: sources/bpf-next/tools/perf/arch/arm64/tests/regs_load.S

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm64/tests/regs_load.S`
- Purpose: arm64 assembly helper storing current GPRs, SP, and a synthetic PC into a buffer.
- Important symbols: `perf_regs_load`, `STR_REG`/`LDR_REG`.
- Dependencies: AArch64 ABI and register numbering matching `perf_regs.h`.
- Integration role: supplies realistic register state for unwind tests.
- Risks/study notes: saves PC as LR and restores `x1` from memory before `ret`; helper assumes zeroed buffer and stable slot layout.
