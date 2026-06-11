# Research: sources/bpf-next/arch/arm64/include/asm/lse.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/lse.h`
- Purpose: helper glue for choosing between LL/SC and LSE atomics plus runtime instruction patching support.
- Key symbols/config: `__LSE_PREAMBLE`, `__lse_ll_sc_body(op, ...)`, and `ARM64_LSE_ATOMIC_INSN(llsc, lse)` which wraps `ALTERNATIVE(..., ARM64_HAS_LSE_ATOMICS)`.
- Integration/risk/study: depends on atomic backends, alternative patching, and CPU caps; the design centralizes dual-path atomic selection, so correctness depends on operation pairs being semantically identical.
