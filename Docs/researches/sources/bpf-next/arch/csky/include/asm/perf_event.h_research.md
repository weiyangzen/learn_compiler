# Research: sources/bpf-next/arch/csky/include/asm/perf_event.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/perf_event.h`
- Purpose: perf helper to synthesize caller regs.
- Key symbols: `perf_arch_fetch_caller_regs(regs, __ip)`.
- Dependencies/integration: uses `regs_fp(regs)` from ABI-specific regdef and current SP via inline asm.
- Risks: frame-pointer assumption must match tracing/unwind conventions.
- Study notes: tiny but ABI-dependent.
