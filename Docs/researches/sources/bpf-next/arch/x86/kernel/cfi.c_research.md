# Research: sources/bpf-next/arch/x86/kernel/cfi.c

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/cfi.c`
- Purpose: trap-side decoding and reporting for Clang CFI failures on x86, supporting both KCFI and FineIBT modes.
- Important symbols/configuration: `decode_cfi_insn()`, `handle_cfi_failure()`, global `cfi_mode`, calls to `is_cfi_trap()`, `decode_fineibt_insn()`, `report_cfi_failure()`, `report_cfi_failure_noaddr()`, `__ADDRESSABLE(__memcpy)`.
- Dependencies: x86 instruction decoder/evaluator, trap `pt_regs`, generic CFI reporting interfaces, compiler-emitted KCFI trap sequence shape.
- Integration role: inspects the instructions before a `ud2` trap to reconstruct the expected type ID and indirect-call target so higher-level CFI reporting can name the violation.
- Risks: decoding is pattern-dependent and assumes a specific compiler sequence; copy/decode failures degrade to address-less reporting; incorrect register-offset evaluation would misidentify targets.
- Study notes: the comment describing the `movl/addl/je/ud2` sequence is the guide for understanding the whole file; runtime logic is just extracting the type ID and target from that pattern.
