## `sources/llvm-project/llvm/test/MC/X86/AVX512F_SCALAR-64.s`

This chunk is part of an LLVM MC X86 assembly/disassembly encoding test for 64-bit AVX-512 scalar instructions. It consists of instruction examples paired with `// CHECK:` expectations, verifying both printed assembly syntax and exact machine-code byte encodings.

Purpose: validate LLVM’s X86 assembler/disassembler handling of scalar AVX-512 forms, especially EVEX encodings, masking, zeroing, embedded rounding, SAE, memory operands, immediates, and legacy VEX fallbacks where applicable.

Important visible instruction families include:

- FMA/FNMADD/FNMSUB scalar forms: `vfmsub231ss`, `vfnmadd132sd/ss`, `vfnmadd213sd/ss`, `vfnmadd231sd/ss`, `vfnmsub132sd/ss`, `vfnmsub213sd/ss`, `vfnmsub231sd/ss`
- Scalar exponent/mantissa/rounding helpers: `vgetexpsd/ss`, `vgetmantsd/ss`, `vrndscalesd/ss`
- Scalar min/max/multiply/move: `vmaxsd/ss`, `vminsd/ss`, `vmulsd/ss`, `vmovsd/ss`
- Reciprocal and reciprocal-square-root estimates: `vrcp14sd/ss`, `vrsqrt14sd/ss`

Important syntax/configuration patterns:

- Mask operands: `{%k2}`
- Zeroing masks: `{z}`
- SAE and rounding controls: `{sae}`, `{rn-sae}`, `{rd-sae}`, `{ru-sae}`, `{rz-sae}`
- Immediate operands: `$0` for `vgetmant*` and `vrndscale*`
- Register coverage compares `%xmm1` and `%xmm15`, exercising both low and extended register encodings.
- Memory addressing coverage includes absolute displacement `485498096`, base `(%rdx)`, base+disp `512(%rdx)` / `256(%rdx)`, indexed forms `512(%rdx,%rax)` and scaled index forms `512(%rdx,%rax,4)`, plus negative displacements.

Dependencies and integration role: this file depends on LLVM’s MC test infrastructure and FileCheck-style `// CHECK:` directives. The visible content is test data, not executable program logic. It integrates with LLVM’s X86 backend by locking down assembler encoding and disassembler printing behavior for AVX-512F scalar instruction forms.

Encoding behavior under test:

- Unmasked legacy-capable scalar instructions often use VEX encodings such as `0xc4`/`0xc5`.
- Masked or zero-masked variants use EVEX encodings beginning with `0x62`.
- Displacement compression is visible: EVEX forms often encode `512` or `256` byte displacements as compact `0x40`/`0xc0` bytes, while VEX forms use full 32-bit displacements.
- `{z}` changes the EVEX prefix byte, commonly flipping to values like `0x8a`, `0x9a`, `0xba`, `0xda`, or `0xfa`.
- Rounding/SAE forms are register-register only in the visible examples and alter EVEX prefix bits.

Risks and maintenance notes:

- This is highly repetitive golden-output testing; small encoder changes can produce many diff lines.
- The chunk begins and ends mid-file, so file-level run lines, target triples, and complete instruction coverage are not visible.
- Some mnemonics use suffix-like assembly spellings such as `vmovsd.s` / `vmovss.s` while the CHECK output normalizes to `vmovsd` / `vmovss`; this is intentional test surface and should be preserved unless syntax rules change.
- Encoding expectations are exact byte-level ABI/tooling contracts for LLVM MC; changing them without matching backend intent risks assembler/disassembler regressions.

Study notes: read this as a matrix test. For each instruction family, compare unmasked, masked, and zero-masked encodings across `%xmm1` and `%xmm15`, register and memory operands, and displacement forms. The main lesson is how EVEX prefix fields encode AVX-512 scalar features: opmask, zeroing, embedded rounding/SAE, register extension, and compressed displacement.
