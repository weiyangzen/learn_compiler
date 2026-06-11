## `sources/llvm-project/llvm/test/MC/X86/avx512-att.s`

This chunk is an LLVM MC X86 assembler test in AT&T syntax. It verifies AVX-512 and related EVEX/VEX instruction parsing, canonical disassembly text, and exact machine-code encodings through `// CHECK:` expectations paired with assembly input lines.

Important covered instruction families include scalar FMA variants (`vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`), unpack/shuffle/permute operations, scalar/vector conversions, gather/scatter-like memory forms, mask-register ops (`kunpckbw`, `kortestw`), broadcasts, move forms, comparisons, reciprocal/sqrt approximations, ternary logic, and half-precision conversions.

The main “symbols” are not program symbols but test patterns:
- `// CHECK:` lines assert normalized instruction spelling and byte encodings.
- `%xmmN`, `%ymmN`, `%zmmN` exercise low and high vector registers, including `%xmm16+`/`%zmm31`.
- `%kN` masks test writemask encoding and `{z}` zeroing.
- `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`, and `{sae}` test EVEX rounding/suppress-all-exceptions bits.
- Memory operands like `508/512`, `1016/1024`, `8128/8192`, and negative counterparts test compressed displacement boundaries.
- Broadcast forms such as `{1to16}` and `{1to8}` test EVEX broadcast encoding.

Dependencies are the LLVM test harness conventions: this file is meant to be run by lit/FileCheck with LLVM MC/disassembler tooling configured elsewhere in the test file. This chunk itself only shows check directives and assembly statements, not the `RUN:` lines.

Integration role: it is a regression test for X86 AVX-512 assembler/disassembler behavior. It protects instruction table definitions, parser aliases, EVEX prefix construction, masking semantics, immediate placement, displacement compression, high-register encoding, and AT&T syntax normalization.

Risks and sharp edges:
- Several duplicate test cases appear intentional or legacy, especially repeated scatter and `vmovd`/`vmovq` forms.
- Some inputs use alias suffixes such as `vmovsd.s`, `vmovss.s`, `vmovapd.s`, and conversion suffixes like `vcvttsd2siq`; checks assert canonical forms without the suffix.
- One visible `CHECK` line for `vcmplepd -1024...` appears to have a malformed encoding bracket/comment text, which may be tolerated only if FileCheck pattern matching still works as intended.
- Whitespace varies heavily; tests may rely on FileCheck substrings rather than strict formatting.
- The chunk starts mid-file, so global target options and run commands are not visible here.

Study notes: this is useful for learning how LLVM validates x86 instruction encodings. The repeated boundary offsets show EVEX compressed displacement scaling by element or vector width. Compare scalar `ss/sd` offsets like `508/512` and `1016/1024` with packed `zmm` offsets like `8128/8192`, and broadcast offsets like `508/512 {1to16}` or `1016/1024 {1to8}`.
