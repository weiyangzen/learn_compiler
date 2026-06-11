# Research: sources/bpf-next/arch/arm64/include/asm/neon.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/neon.h`
- Purpose: public kernel NEON usage API.
- Key symbols/config: `cpu_has_neon()` maps to `system_supports_fpsimd()`, and callers use `kernel_neon_begin()/kernel_neon_end()` to borrow FP/SIMD state.
- Integration/risk/study: depends on `fpsimd.h`; runtime correctness depends on surrounding FP ownership/scheduling logic, not this header itself.
