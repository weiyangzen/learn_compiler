## `sources/llvm-project/llvm/lib/Target/X86/X86InstrSSE.td`

Partial TableGen source defining X86 SSE-family instruction records and selection patterns from the start of `X86InstrSSE.td` through early SSE4.1 extract setup. It is a backend specification file used to generate LLVM instruction descriptions for encoding/decoding, instruction selection, scheduling, aliases, and side-effect modeling.

**Purpose and Scope**

This chunk covers SSE1/SSE2 scalar and packed FP operations, vector zero/all-ones pseudos, scalar and packed moves, conversions, compares, shuffles, unpacks, logical/arithmetic ops, non-temporal stores, prefetch/fence/MXCSR operations, SSE2 integer vector ops, SSE3/SSSE3 ops, and the beginning of SSE4.1 packed sign/zero extend and extract definitions.

**Important Symbols and Configuration**

Key multiclasses abstract repeated instruction forms:

- `sse12_fp_scalar`, `sse12_fp_scalar_int`, `sse12_fp_packed`, `sse12_fp_packed_logical_rm`: scalar/packed FP binary and logical instruction families.
- `sse12_move`, `sse12_move_rm`, `sse12_mov_packed`, `sse12_mov_hilo_packed`: scalar and packed move/load/store forms.
- `sse12_cvt_s`, `sse12_cvt_p`, `sse12_vcvt_avx`, `sse12_cvt_sint*`: scalar/packed FP/integer conversions.
- `sse12_cmp_scalar`, `sse12_ord_cmp`, `sse12_cmp_packed`: compare instructions, including EFLAGS-producing `COMI/UCOMI`.
- `sse12_shuffle`, `sse12_unpack_interleave`, `sse12_extr_sign_mask`: shuffle, unpack, and sign-mask extraction.
- `PDI_binop_*`, `sse2_pack`, `sse2_unpack`, `sse2_pshuffle`: SSE2 integer vector arithmetic, logical, shifts, pack/unpack, shuffle.
- `sse_fp_unop_*`, `sse1_fp_unop_p`, `sse2_fp_unop_p`: unary FP ops such as `sqrt`, `rsqrt`, `rcp`.
- `sse3_replicate_*`, `sse3_addsub`, `S3*_Int`: SSE3 replicate, addsub, horizontal add/sub.
- `SS3I_*`, `ssse3_palignr`: SSSE3 abs, horizontal integer ops, sign ops, byte shuffle, align.
- `SS41I_pmovx_*`: SSE4.1/AVX packed sign/zero extension setup.

Important instruction families visible include `MOVSS/MOVSD`, `MOVAPS/MOVUPS/MOVAPD/MOVUPD`, `CVT*`, `CMP*`, `UCOMI/COMI`, `SHUF*`, `UNPCK*`, `MOVMSK*`, `PAND/POR/PXOR/PANDN`, `ADD/SUB/MUL/DIV/MIN/MAX`, `SQRT/RSQRT/RCP`, `MOVNT*`, `PREFETCH*`, `CLFLUSH`, `PAUSE`, `SFENCE/LFENCE/MFENCE`, `LDMXCSR/STMXCSR`, `MOVDQA/MOVDQU`, `PADD*/PSUB*/PMUL*/PMIN*/PMAX*/PAVG*`, `PSLL*/PSRL*/PSRA*`, `PCMPEQ*/PCMPGT*`, `PSHUFD/PSHUFHW/PSHUFLW`, `PACK*`, `PUNPCK*`, `PINSRW/PEXTRW`, `PMOVMSKB`, `MASKMOVDQU`, `MOVD/MOVQ`, `MOVSHDUP/MOVSLDUP/MOVDDUP`, `LDDQU`, `HADD/HSUB`, `PABS*`, `PSHUFB`, `PALIGNR`, `MONITOR/MWAIT`, and `PMOVSX/PMOVZX`.

**Dependencies**

This file depends heavily on X86 TableGen infrastructure defined elsewhere: instruction base classes such as `I`, `SI`, `PI`, `PDI`, `VPSI`, `VPDI`, `S3I`, `SS38I`, `SS48I`; encoding decorators such as `TB`, `PD`, `XS`, `XD`, `VEX`, `VVVV`, `VEX_L`, `VEX_LIG`, `WIG`, `REX_W`; register classes such as `VR128`, `VR256`, `FR32`, `FR64`, `GR32`, `GR64`; memory operands such as `f128mem`, `i128mem`, `ssmem`, `sdmem`; predicates such as `UseSSE1`, `UseSSE2`, `UseSSE3`, `UseSSSE3`, `UseSSE41`, `HasAVX`, `HasAVX2`, `NoVLX`, `NoAVX512`; and scheduling resources such as `SchedWriteFMoveLS`, `SchedWriteVecALU`, `WriteFence`, `WriteLDMXCSR`.

It also relies on SelectionDAG nodes, pattern fragments, and intrinsics such as `X86Movss`, `X86cmps`, `X86any_fcmp`, `X86PAlignr`, `int_x86_sse_ldmxcsr`, and many load/store fragments.

**Integration Role**

The records here feed LLVM TableGen to produce X86 backend instruction metadata used by:

- instruction selection from SelectionDAG patterns;
- MC assembler/disassembler encoding and aliases;
- scheduler/resource modeling;
- register allocation constraints for destructive SSE two-address forms;
- AVX three-address alternatives;
- execution-domain selection and later domain-fixing passes;
- pseudo expansion such as zero constants through `V_SET0`, `AVX_SET0`, and `FsFLD0*`.

The file also encodes nuanced ABI/tooling-visible behavior: MXCSR use/defs, EFLAGS defs, memory side effects, exception behavior, alignment-sensitive loads/stores, non-temporal store selection, and assembler compatibility aliases.

**Risks and Sharp Edges**

Predicate ordering and feature gating are high risk. Many definitions split behavior between SSE, AVX, AVX2, AVX512-disabled `NoVLX`, and size-optimized forms. A small predicate change can make the wrong encoding selectable or shadow a later AVX512/VLX definition.

Two-address SSE forms use `Constraints = "$src1 = $dst"` while AVX forms are often three-address. Mixing those up changes register allocation semantics and can introduce invalid code or missed optimizations.

Scalar FP moves and ops have partial-register/high-lane behavior. Several comments explicitly avoid folded memory forms except under `OptForSize` because folding may introduce partial register updates or false dependencies.

`Uses = [MXCSR]`, `Defs = [MXCSR]`, and `mayRaiseFPException = 1` are semantically important for FP conversions/arithmetic. Missing them would misrepresent exception and rounding behavior.

Assembler/disassembler aliases, especially reversed `*_REV` forms and `.s` aliases, are compatibility-sensitive. They affect accepted assembly and disassembly output even when not used for codegen.

Aligned vs unaligned patterns are distinct. Incorrectly mapping `alignedload/alignedstore` to unaligned instructions, or vice versa, can alter fault behavior or performance assumptions.

**Study Notes**

Read this as a pattern-generation file, not normal imperative code. The core structure is: define a parameterized multiclass, instantiate it for SSE/AVX variants, then add explicit `Pat` rules for special DAG shapes.

Track these dimensions for each instruction family: scalar vs packed, FP vs integer execution domain, SSE destructive vs AVX non-destructive, register vs memory form, aligned vs unaligned memory, and whether the instruction is codegen-only or assembler-visible.

The comments are especially useful around zero-vector pseudos, scalar moves, MOVH/MOVL patterns, partial-register update avoidance, and AVX1 integer operations implemented with FP-domain instructions.
