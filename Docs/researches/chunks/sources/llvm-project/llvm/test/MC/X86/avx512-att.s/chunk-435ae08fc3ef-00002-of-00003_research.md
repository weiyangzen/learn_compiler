## `sources/llvm-project/llvm/test/MC/X86/avx512-att.s`

This chunk is an LLVM MC assembler/disassembler regression test for AT&T-syntax x86 AVX-512 encodings. It consists of assembly instructions paired with `// CHECK:` expectations for printed instruction forms and exact byte encodings.

Purpose:
- Verifies encoding of many AVX-512 instruction families in AT&T syntax.
- Covers register, memory, indexed memory, broadcast memory, immediate, rounding, SAE, mask, and zeroing-mask forms.
- Exercises EVEX prefix behavior heavily, including high registers such as `%zmm29`, `%xmm30`, `%r13d`, `%r8`, and mask registers `%k1` through `%k7`.

Important tested instruction groups:
- Vector shifts: `vpsllvd`, `vpsllvq`, `vpsrld`, `vpsrlq`, `vpsravd`, `vpsravq`, `vpsraq`, immediate shift variants.
- Fixup/round/scale/conversion: `vfixupimm*`, `vgetexp*`, `vscalef*`, `vrndscale*`, `vcvt*`.
- Permute/shuffle: `vperm*`, `vpermi2*`, `vshuf*`, `vpshufd`.
- FMA families: `vfmadd*`, `vfmsub*`, `vfmaddsub*`, `vfmsubadd*`, `vfnmadd*`, `vfnmsub*`, including `132`, `213`, and `231` operand-order variants.
- Compress/expand: `vcompresspd`, `vcompressps`, `vexpandpd`, `vexpandps`.
- Gather/scatter: `vpgather*`, `vgather*`, `vpscatter*`.
- Absolute value: `vpabsd`, `vpabsq`.

Configuration and dependencies:
- Depends on LLVM’s MC test pipeline and FileCheck-style `// CHECK:` comments.
- The exact RUN lines are not visible in this chunk, but the visible syntax is intended for a tool that emits instruction text and `encoding: [...]` byte lists.
- Test data depends on X86 AVX-512 instruction definitions, AT&T parser rules, EVEX encoding logic, displacement compression, and formatter behavior.

Integration role:
- Acts as a low-level ABI/binary-tooling regression test: any change to assembler parsing, instruction selection, EVEX prefix construction, ModRM/SIB emission, displacement compression, or disassembler printing can fail these checks.
- Particularly important for preserving byte-exact machine-code output for AVX-512 forms.

Notable coverage patterns:
- Repeated boundary checks for compressed displacement:
  - Full zmm memory vectors often use `8128`, `8192`, `-8192`, `-8256`.
  - Broadcast or narrower element forms use limits such as `508/512`, `1016/1024`, or `4064/4096`.
- Tests compare compressed 8-bit displacement encodings against fallback 32-bit displacement encodings.
- Masking is tested with `{%kN}` and zeroing with `{z}`.
- Rounding/exception controls include `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`, and `{sae}`.
- Some instructions intentionally test aliases or width suffixes, e.g. `vcvtsi2sd` vs `vcvtsi2sdl`, `vcvtusi2ss` vs `vcvtusi2ssl`.

Risks and maintenance notes:
- This file is large and highly repetitive; manual edits are error-prone because operands, printed checks, and byte encodings must stay synchronized.
- Small EVEX bit changes can affect mask, zeroing, broadcast, rounding, vector length, or register-extension fields.
- The chunk starts and ends mid-file, so surrounding test directives and final instruction completion are not visible.
- Duplicate-looking scatter checks are visible; they may be intentional coverage but should be handled carefully before deduplication.

Study notes:
- Read each block as: expected assembly print, expected encoding bytes, then source assembly.
- The displacement-boundary cases are useful examples for learning AVX-512 compressed displacement scaling.
- The FMA blocks are good references for how operand-order mnemonics map to different opcodes while keeping similar operand shapes.
