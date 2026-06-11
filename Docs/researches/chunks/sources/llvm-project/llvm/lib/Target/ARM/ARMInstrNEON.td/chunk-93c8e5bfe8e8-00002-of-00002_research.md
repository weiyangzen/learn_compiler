## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrNEON.td`

This chunk is a large TableGen slice of LLVM’s ARM NEON instruction descriptions. It defines real instructions, pseudo-instructions, instruction-selection patterns, assembler aliases, decoder routing, and subtarget feature predicates for many NEON/vector operations.

**Purpose and scope:** covers bitwise ops, absolute difference, min/max, pairwise ops, reciprocal estimates, shifts, abs/neg/count, moves, lane extract/insert, duplicate, narrow/extend, conversions, reverse/shuffle/table lookup, ARMv8 rounding/crypto, scalar FP lowering through NEON, endian-sensitive bitcasts, extending-load combines, assembler pseudo forms for structure loads/stores, and ARMv8.6 BF16 instructions.

**Important symbols and patterns:**
- `VMVN*`, `VMOV*`, `VORN*`, `VBSL*`, `VBIF*`, `VBIT*`, `VBSP*`: bitwise/move/select instructions, including rematerializable immediates and pseudo selection to avoid TwoAddress copy insertion.
- `VABD*`, `VABDL*`, `VABA*`, `VABAL*`, `VMAX*`, `VMIN*`, `VMAXNM*`, `VMINNM*`: arithmetic comparison families, with integer, `f32`, `f16`, ARMv8 numeric-min/max variants.
- `VPADD*`, `VPADDL*`, `VPADAL*`, `VPMAX*`, `VPMIN*`: pairwise operations.
- `VRECPE*`, `VRECPS*`, `VRSQRTE*`, `VRSQRTS*`: reciprocal and reciprocal-square-root estimate/step intrinsics.
- `VSHL*`, `VSHR*`, `VSHLL*`, `VSHRN*`, `VRSH*`, `VQSH*`, `VSRA*`, `VSLI`, `VSRI`: immediate/register, rounding, saturating, narrowing, long, and accumulate shift forms.
- `VGETLN*`, `VSETLN*`, `VDUP*`, `VDUPLN*`: lane transfer and splat operations between GPR/HPR/SPR/DPR/QPR classes.
- `VCVT*`, `VCVT_FPI`, `VRINT_FPI`: vector conversions and ARMv8 rounding forms, including `f16`, fixed-point aliases with `#0`, and half/single conversions.
- `VREV64*`, `VREV32*`, `VREV16*`, `VEXT*`, `VTRN*`, `VUZP*`, `VZIP*`, `VTBL*`, `VTBX*`: shuffle, extraction, table lookup, and table extension support.
- `AES*`, `SHA*`: ARMv8 crypto instruction definitions gated by `HasAES` / `HasSHA2`.
- `BF16VDOT*`, `VMMLA`, `VBF16MAL*`, `BF16_VCVT`: ARMv8.6 BF16 dot/matrix/multiply-accumulate/conversion instructions.

**Configuration and predicates:** instruction availability is heavily controlled with `Requires` and `Predicates`, especially `HasNEON`, `HasFullFP16`, `HasFP16`, `HasBF16`, `HasV8`, `HasFPARMv8`, `HasAES`, `HasSHA2`, `HasZCZ`, `IsLE`, `IsBE`, `HasFastVGETLNi32`, `HasSlowVGETLNi32`, `HasFastVDUP32`, and `HasSlowVDUP32`. Some ARMv8 encodings use `PostEncoderMethod = "NEONThumb2V8PostEncoder"` and decoder namespaces such as `v8NEON`, `v8Crypto`, and `VFPV8`.

**Dependencies visible in the chunk:** relies on many TableGen base classes and operands defined elsewhere, including `N1ModImm`, `N2V*`, `N3V*`, `NVDup`, `NVGetLane`, `NVSetLane`, `PseudoNeonI`, `ARMPseudoExpand`, `NEONInstAlias`, `NEONDataTypeAsmPseudoInst`, register classes like `DPR`, `QPR`, `GPR`, `SPR`, `HPR`, and selection DAG nodes/intrinsics such as `ARMvmovImm`, `ARMvshlImm`, `NEONvext`, `int_arm_neon_*`, `ARMVectorRegCastImpl`.

**Integration role:** this file feeds LLVM TableGen to generate ARM instruction encoders/decoders, asm parser aliases, disassembler namespaces, instruction-selection rules, register constraints, and pseudo expansion metadata. The numerous `Pat` entries connect LLVM IR/SelectionDAG vector operations and ARM NEON intrinsics to concrete instructions or pseudo-instructions.

**Risks and sharp edges:**
- Encoding bits are often manually assigned through `Inst{...}`; small bit mistakes can silently break assembler/disassembler behavior.
- Predicate combinations are subtle, especially `HasNEON` with `HasFullFP16`, `HasBF16`, ARMv8-only operations, and fast/slow microarchitecture alternatives.
- Endianness handling is explicit and duplicated; BE bitcasts and extending-load patterns insert `VREV*` operations and are easy to regress.
- Alias coverage is broad and can conflict with immediate parsing, datatype suffixes, Q-register mnemonic aliases, or GAS compatibility behavior.
- Pseudos such as `VBSP*`, `VTBL3Pseudo`, `VTBX4Pseudo`, and structure load/store asm pseudos depend on later expansion or custom parser handling.

**Study notes:** read this as a declarative contract between LLVM’s ARM backend and TableGen. For any instruction family, track four things together: encoding template, register class shape, feature predicate, and DAG/alias pattern. The most fragile areas in this chunk are lane-index encoding, immediate canonicalization between `VMOV`/`VMVN`, endian-specific bitconvert lowering, and BF16/FP16 feature gating.
