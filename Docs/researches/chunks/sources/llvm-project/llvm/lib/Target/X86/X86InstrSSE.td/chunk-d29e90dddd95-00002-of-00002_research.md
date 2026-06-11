## `sources/llvm-project/llvm/lib/Target/X86/X86InstrSSE.td`

This chunk is a large TableGen definition block for X86 SIMD and related scalar instructions, spanning SSE4.1/SSE4.2, AES/SHA/PCLMUL/SSE4A, AVX, AVX2, GFNI, AVX-VNNI, AVX-IFMA, AVX-NE-CONVERT, SM3/SM4, and related codegen patterns. It defines instruction encodings, assembly strings, register/memory forms, SelectionDAG patterns, feature predicates, scheduling classes, implicit register effects, and assembler aliases.

Important symbols and structures:

- `multiclass` templates generate families of instruction forms:
  - `SS41I_extract*`, `SS41I_insert*`, `sse41_fp_unop_*`, `SS48I_binop_rm`, `SS41I_blend_rmi`
  - `SS42I_binop_rm`, `pcmpistrm_SS42AI`, `SS42AI_pcmpestr*`
  - `AESI_binop_rm_int`, `SHAI_binop`, `vpclmulqdq`
  - `avx_broadcast_rm`, `avx2_broadcast`, `avx2_perm`, `avx2_var_shift`, `avx2_gather`
  - `GF2P8MULB_rm`, `GF2P8AFFINE_rmi`, `avx_vnni_rm`, `avx_dotprod_rm`
- Instruction defs use TableGen base classes such as `SS4AIi8`, `SS48I`, `SS428I`, `AVX8I`, `AVX28I`, `AVXAIi8`, `AVX2AIi8`, `AES8I`, `AESAI`, `PCLMULIi8`, `I`, `Ii8`, and `ITy`.
- Feature gating is central:
  - `UseSSE41`, `UseSSE42`, `HasAVX`, `HasAVX2`, `HasF16C`, `HasAES`, `HasSHA`, `HasSHA512`, `HasCRC32`, `HasPCLMUL`, `HasSSE4A`, `HasGFNI`, `HasAVXVNNI`, `HasAVXVNNIINT8`, `HasAVXVNNIINT16`, `HasAVXIFMA`, `HasAVXNECONVERT`, `HasSM3`, `HasSM4`
  - Negative/avoidance predicates such as `NoVLX`, `NoBWI`, `NoDQI`, `NoAVX10_2`, `NoVLX_Or_NoBWI`, `NoVLX_Or_NoVAES`, `NoVLX_Or_NoVPCLMULQDQ`
- Encoding modifiers are heavily used:
  - `VEX`, `VVVV`, `VEX_L`, `VEX_LIG`, `WIG`, `REX_W`, `OpSize16`, `OpSize32`, `TA`, `TB`, `T8`, `PD`, `XS`, `XD`, `NF`, `PL`, `ExplicitVEXPrefix`
- SelectionDAG pattern dependencies include X86-specific nodes and intrinsics:
  - `X86pextrb`, `X86pextrw`, `X86pinsrb`, `X86insertps`, `X86any_VRndScale`, `X86ptest`, `X86testp`, `X86Blendi`, `X86Blendv`, `X86pclmulqdq`, `X86VBroadcast`, `X86VPerm2x128`, `X86VPermv`, `X86VPermi`, `X86GF2P8mulb`, `X86vpdp*`
  - Intrinsics such as `int_x86_sse41_dpps`, `int_x86_sse42_crc32_*`, `int_x86_aesni_*`, `int_x86_sha*`, `int_x86_avx_maskload_*`, `int_x86_avx2_maskstore_*`
- Immediate transforms are ABI/codegen-sensitive:
  - `BlendCommuteImm*`, `BlendScaleImm*`, `BlendScaleCommuteImm*`
  - `PCLMULCommuteImm`
  - `Perm2XCommuteImm`
  - insert/extract helper transforms like `INSERT_get_vinsert128_imm`, `INSERT_get_vperm2x128_commutedimm`, `EXTRACT_get_vextract128_imm`

Integration role:

- This file feeds LLVM TableGen to produce X86 instruction descriptions for encoding/decoding, assembly parsing/printing, instruction selection, scheduling, and MC layer behavior.
- The `Pat` definitions map SelectionDAG nodes, loads/stores, vector inserts/extracts, broadcasts, masked operations, blends, rounds, and crypto/dot-product intrinsics onto concrete X86 instructions.
- The `Sched<[...]>` annotations connect each instruction form to scheduling models, including folded memory variants and read-after-fold behavior.
- `Defs`, `Uses`, `Constraints`, `mayLoad`, `mayStore`, `mayRaiseFPException`, `hasSideEffects`, and implicit operands model machine-level effects such as `EFLAGS`, `MXCSR`, `XMM0`, `EAX/EDX`, `RAX/RDX`, and gather mask writeback.

Risks and sharp edges:

- Predicate interactions are easy to break. Many AVX forms are intentionally disabled when AVX-512VL/BWI/DQI/VAES/VPCLMUL alternatives should win.
- Commutable patterns with memory operands depend on exact immediate transforms; a wrong mask transform silently changes semantics.
- Several instructions have implicit operands, especially `XMM0` for SSE blend/SHA forms and `EFLAGS` for test/string instructions.
- Rounding instructions read `MXCSR` and may raise FP exceptions; these properties matter for optimization legality.
- Masked gather definitions use early-clobber and tied mask writeback constraints, which are critical for register allocation.
- Some integer operations are intentionally emitted through FP-domain instructions under AVX1, relying on later domain-fixing passes.
- The chunk contains duplicate-looking pattern blocks for some vector widths, notably repeated `v16i8/v32i8` insert/extract lowering entries; these may be deliberate or historical but deserve caution when editing.

Study notes:

- Read suffixes as forms: `rr`, `rm`, `rri`, `rmi`, `mri`, `mr`, `Y*` usually means 256-bit YMM form.
- `Constraints = "$src1 = $dst"` marks legacy two-address SSE encodings; VEX/AVX forms usually use separate destination and sources.
- `memop` vs `load` matters: legacy SSE patterns often use `memop*` fragments, while AVX forms usually use explicit `load*`.
- `InstAlias` entries are assembler-facing conveniences and may not participate in codegen patterns.
- When modifying this area, validate both codegen and assembly/disassembly behavior because the same definitions influence instruction selection and MC syntax.
