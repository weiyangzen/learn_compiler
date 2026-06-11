# Research: sources/bpf-next/arch/arm64/include/asm/compiler.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/compiler.h`
Purpose: compiler/inline-asm helpers for pointer-auth stripping and asm arch preamble injection. Key symbols: `ARM64_ASM_PREAMBLE`, `xpaclri()`, `ptrauth_strip_kernel_insn_pac()`, `ptrauth_strip_user_insn_pac()`, override of `__builtin_return_address`. Depends on pointer-auth config flags; integrates with stack unwinding and return-address inspection. Risks/study: overriding `__builtin_return_address` is invasive and only safe because the PAC stripping policy is explicit here.
