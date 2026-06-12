# Chunk Research: chunk_af5046abbd2e_0020

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 310241-318945

## Scope

This chunk is the final slice of the generated Arm intrinsic metadata JSON. It starts inside the already-open `vsubl_s16` record, then covers complete Neon intrinsic records from `vsubl_s32` through `__jcvt`, and ends with the closing `]` for the top-level JSON array.

The data is declarative. Each record describes a SIMD intrinsic's public name, C-style argument list, return type, register/operand preparation, supported architecture tags, and one or more instruction mnemonics used to implement or model the intrinsic. The visible records are concentrated in the tail of the alphabetized Neon table: subtract/widen subtract, dot-product and matrix multiply-accumulate forms, table lookup/extension, transpose/interleave/deinterleave shuffles, bit-test compares, signed saturating add with unsigned operand, exclusive-or-and-rotate, zip operations, and the scalar JavaScript-conversion helper `__jcvt`.

## APIs And Data Defined

- `vsubl_*` and `vsubq_*` records describe widening subtract and 128-bit vector subtract intrinsics. Signed forms map to `SSUBL` or `SUB`, unsigned forms map to `USUBL` or `SUB`, and floating forms map to `FSUB`.
- `vsubw_*` and `vsubw_high_*` describe widening subtract from a wide accumulator, using `SSUBW`/`USUBW` for low halves and `SSUBW2`/`USUBW2` for high-half AArch64-only variants.
- `vsudot_*`, `vusdot_*`, and `vusmmlaq_s32` describe mixed signed/unsigned dot-product and matrix multiply-accumulate APIs. They take an accumulator `r`, byte-vector inputs, optional lane selectors, and return signed 32-bit accumulators. Instructions are `SUDOT`, `USDOT`, and `USMMLA`.
- `vtbl1_*` through `vtbl4_*` and `vtbx1_*` through `vtbx4_*` describe byte table lookup and table extension APIs for polynomial, signed, and unsigned 8-bit vector types. They use `TBL`, `TBX`, or synthesized multi-instruction forms such as `MOVI`, `CMHS`, `TBL`, `BIF`.
- `vtrn1*`, `vtrn2*`, `vtrn*`, and `vtrnq*` describe transpose/interleave operations over 8/16/32/64-bit lanes and float, polynomial, signed, and unsigned types. Single-result forms map to `TRN1` or `TRN2`; pair-return forms use both `TRN1` and `TRN2`.
- `vtst*`, `vtstd_*`, and `vtstq*` describe bitwise test intrinsics returning unsigned mask vectors or scalars. These map to `CMTST`, with some 64-bit vector/scalar variants marked A64-only and `vtst_p64`/`vtstq_p64` marked A32/A64.
- `vuqadd*` records describe signed saturating add with unsigned operand, mapping to `SUQADD`. They cover scalar byte/halfword/word/doubleword and 64-bit/128-bit vector forms, all A64-only in this chunk.
- `vuzp1*`, `vuzp2*`, `vuzp*`, and `vuzpq*` describe unzip/deinterleave operations. Single-result forms map to `UZP1` or `UZP2`; pair-return forms use both `UZP1` and `UZP2`.
- `vxarq_u64` describes the A64 `XAR` intrinsic over `uint64x2_t` with an immediate `imm6` constrained to 0-63.
- `vzip1*`, `vzip2*`, `vzip*`, and `vzipq*` describe zip/interleave operations. Single-result forms map to `ZIP1` or `ZIP2`; pair-return forms use both `ZIP1` and `ZIP2`.
- `__jcvt` is the final record. It takes `float64_t a`, returns `int32_t`, prepares `a` in `Dn`, is A64-only, and maps to `FJCVTZS`.

The schema fields visible in this chunk are consistent with earlier generated records: `SIMD_ISA`, `name`, `arguments`, `return_type.value`, `Arguments_Preparation`, `Architectures`, and `instructions`. `Arguments_Preparation` encodes both direct register classes such as `Vn.16B`, `Vm.4S`, `Vd.2S`, `Dn`, `Dd`, `Bd`, `Hd`, and synthetic operand construction such as `Zeros(64):a`, `a.val[1]:a.val[0]`, and `b.val[3]:b.val[2]`.

## Control Flow

There is no runtime control flow inside the JSON itself. Control flow appears when downstream generators or validation tools iterate the top-level array and emit Rust bindings, target-feature gates, intrinsic tests, or documentation from each record.

The effective consuming flow is:

1. Load the top-level JSON array of intrinsic records.
2. For each record, derive a public intrinsic declaration from `name`, `arguments`, and `return_type`.
3. Use `Arguments_Preparation` to map function parameters, immediate constraints, lane selectors, concatenated table operands, zero-extended operands, and accumulator/result registers onto the assembly or IR-level operand model.
4. Use `Architectures` to decide which Arm target variants expose the intrinsic.
5. Use `instructions` to associate the intrinsic with a single instruction or a required instruction sequence.

Pair-return APIs such as `vtrn_*`, `vuzp_*`, and `vzip_*` are represented as one API returning an `x2` aggregate type while listing two instructions in one instruction sequence. Accumulate APIs such as `vsudot_*`, `vusdot_*`, `vusmmlaq_s32`, and `vuqadd*` encode the accumulator/result argument in `Vd`/`Dd`/scalar destination registers, which downstream code must treat as tied state rather than as an independent read-only operand.

## State And Data Effects

- The chunk defines immutable metadata only; it performs no computation, mutation, I/O, or target probing.
- Generated consumers will treat records as authoritative state for which intrinsics exist, which argument and return types they use, which target architecture tags gate them, and which instruction names back them.
- Immediate and lane state is encoded explicitly for several APIs. `vsudot_*` and `vusdot_*` lane forms constrain `lane` to 0-1 for 8-byte lane sources and 0-3 for 16-byte lane sources. `vxarq_u64` constrains `imm6` to 0-63.
- Table lookup records depend on synthetic state construction. `vtbl1_*` zero-extends an 8-byte table into a 16-byte register, `vtbl3_*` and `vtbx3_*` zero-fill the fourth 8-byte slot, and `vtbl4_*`/`vtbx4_*` concatenate two 16-byte register groups.
- Architecture state varies by family. Many baseline Neon vector forms are tagged `v7`, `A32`, and `A64`; A64-only forms include `vsubq_f64`, high-half `vsubw_high_*`, `vuqadd*`, `vxarq_u64`, and `__jcvt`; dot-product and matrix-multiply records in this chunk are tagged `A32` and `A64` without `v7`.

## Dependencies

- The source depends on the JSON schema used by `stdarch` intrinsic-data tooling. The exact consumers are outside this chunk, but they must understand the field names, C-style type strings, register preparation mini-language, architecture tags, and instruction sequence layout.
- Type names such as `int8x8_t`, `uint8x16_t`, `poly8x8x4_t`, `float16x8_t`, and aggregate return types like `uint8x16x2_t` depend on the Arm Neon type model used elsewhere in the Rust `stdarch` generation pipeline.
- Instruction mnemonics depend on Arm architecture semantics: `SSUBL`, `USUBL`, `SUB`, `FSUB`, `SUDOT`, `USDOT`, `USMMLA`, `TBL`, `TBX`, `TRN1`, `TRN2`, `CMTST`, `SUQADD`, `UZP1`, `UZP2`, `XAR`, `ZIP1`, `ZIP2`, and `FJCVTZS`.
- Register-preparation strings depend on a parser or convention that can interpret lane widths/counts (`Vn.8B`, `Vm.2D`), scalar FP/SIMD registers (`Dn`, `Dm`, `Sd`, `Sn`, `Bd`, `Bn`, `Hd`, `Hn`), adjacent registers (`Vn+1.16B`), tuple fields (`a.val[1]:a.val[0]`), and synthetic zero-prefix notation (`Zeros(64):...`).
- The top-level JSON closing bracket is in this range, so whole-file JSON validity depends on all earlier chunks providing a valid array prefix and this chunk preserving the final record/comma/bracket structure.

## Risks And Invariants

- The requested line range starts mid-record. `vsubl_s16` begins before line 310241, so chunk-local parsing from the first requested line is not standalone JSON. Any worker or validator must include context before the chunk to parse that first visible object.
- The range ends at the file terminator. Adding a trailing comma after `__jcvt`, deleting the final `]`, or treating this as a partial snippet would break whole-file JSON parsing.
- `vtbx4_p8`, `vtbx4_s8`, and `vtbx4_u8` have arguments named `idx`, but `Arguments_Preparation` maps `"c"` to `Vm.8B` instead of mapping `"idx"`. This may be an intentional upstream data quirk or a schema bug, but it is visible in this chunk and is a high-risk mismatch for generators that require preparation keys to match argument names.
- Lane/immediate bounds are semantic API contracts. Widening a lane range, dropping `const int`, or losing the `imm6` 0-63 constraint could permit invalid codegen or miscompile tests.
- Architecture tags are not uniform across similar-looking families. For example, `vtst_s64`/`vtst_u64` are A64-only while `vtst_p64` is A32/A64, and dot-product records lack the `v7` tag despite being available to both A32 and A64 metadata. Consumers must not infer architecture support from name shape alone.
- Pair-return shuffle records list two instruction mnemonics in one sequence. A generator that assumes one instruction per intrinsic would mishandle `vtrn_*`, `vuzp_*`, and `vzip_*` aggregate-return APIs.
- Table lookup/extension records rely on operand concatenation and zero-padding strings. Treating those strings as plain argument names would lose the table layout needed to model `TBL`/`TBX` correctly.
- Accumulator/destination preparation for dot-product and saturating add forms uses destination registers for input `r`/`a`. Optimizers or codegen tests must preserve this tied operand behavior.

## Unresolved Cross-Chunk References

- The beginning of `vsubl_s16` is in the previous chunk; this chunk only sees its trailing arguments, return type, register preparation, architectures, and `SSUBL` instruction.
- Earlier chunks define the preceding entries in the same top-level array and establish whether adjacent intrinsic families have complete signed/unsigned/poly/float coverage.
- The actual Rust generator, schema validation rules, generated Rust source, tests, and feature-gating logic are outside this chunk. This report can infer expected consumers but cannot verify their implementation here.
- The meaning of architecture tags such as `v7`, `A32`, and `A64`, including finer feature gates for dot product, I8MM, SHA3/XAR, FP16, and JSCVT, must be resolved in generator code or adjacent metadata not visible in this range.
- The source of truth for whether the `vtbx4_*` `"c"` preparation key is accepted, ignored, or erroneous is outside this chunk.
