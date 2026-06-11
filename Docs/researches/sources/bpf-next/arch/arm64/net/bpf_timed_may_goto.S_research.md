# Research: sources/bpf-next/arch/arm64/net/bpf_timed_may_goto.S

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/arm64/net/bpf_timed_may_goto.S`
- Purpose: ARM64 assembly helper for verifier-emitted timed `may_goto` support.
- Key symbols: `arch_bpf_timed_may_goto`; preserves BPF-visible regs `R0-R5`, computes pointer from `BPF_REG_AX` (`x9`) plus `BPF_FP` (`x25`), calls `bpf_check_timed_may_goto`, returns result in `x9`.
- Dependencies/integration: called from JITed BPF via custom calling convention noted in `bpf_jit_comp.c`; assumes FP setup by the JIT.
- Risks: ABI is nonstandard on purpose; any JIT/register mapping change breaks it.
- Study notes: this is a narrow shim, not a generic helper veneer.
