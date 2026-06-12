# Chunk Research: chunk_5459e7e5d846_0002

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 16346-32509

## Scope

This chunk is a JSON data slice from the ARM intrinsics reference file used by `stdarch`. It contains metadata records for AArch64 SVE and SVE2 intrinsics: public intrinsic names, C-style argument signatures, return types, register/immediate preparation metadata, architecture tags, and expected instruction mnemonics.

The requested range starts inside the record for `svasr_wide[_n_s16]_z`, whose object begins at line 16340, and ends inside the record for `svcmpne[_s32]`, whose object ends at line 32536. Counting records that overlap the range, the slice covers 487 intrinsic objects: 485 complete records plus one partial boundary record at each end. The visible `name` fields inside the requested line range run from `svasr_wide[_n_s32]_m` at line 16378 through `svcmpne[_s32]` at line 32508.

## APIs And Data Surface

There are no executable functions or Rust exports in this chunk. The API surface is data consumed by tooling and verification code.

Each intrinsic object follows the file-level schema:

- `SIMD_ISA`: either `SVE` or `SVE2` in this chunk.
- `name`: ACLE-style intrinsic spelling, often with bracketed optional type components such as `svcmpge[_n_s32]`.
- `arguments`: ordered C-like parameter declarations, usually `svbool_t pg` plus vector/scalar operands, or data/vector operands for non-predicated SVE2 operations.
- `return_type.value`: vector, predicate, scalar, or `void` return type. This chunk returns mostly `svbool_t` predicates and SVE vector types.
- `Arguments_Preparation`: per-argument register/immediate metadata, including lane widths such as `Pg.B`, `Pg.H`, `Pg.S`, `Pg.D`, tied registers such as `Zop1.S|Ztied1.S`, scalar/vector splat forms such as `Zop2.D[*]`, and lane immediates in lane-form operations.
- `Architectures`: always includes `A64` for records overlapping this chunk.
- `instructions`: one or more alternative instruction sequences. Many predicated merging/zeroing forms include `MOVPRFX` followed by the operation.

Major intrinsic families visible in the chunk:

- Shift families: `svasr_wide` and `svasrd`.
- SVE2 bit manipulation/bit select families: `svbcax`, `svbdep`, `svbext`, `svbgrp`, `svbsl`, `svbsl1n`, `svbsl2n`.
- Bitwise clear and predicate-break families: `svbic`, `svbrka`, `svbrkb`, `svbrkn`, `svbrkpa`, `svbrkpb`.
- Complex arithmetic families: `svcadd`, `svcdot`, `svcdot_lane`, `svcmla`, `svcmla_lane`.
- Clamp and count/last-active families: `svclamp`, `svclasta`, `svclastb`, `svcls`, `svclz`.
- Comparison families: `svcmpeq`, `svcmpeq_wide`, `svcmpge`, `svcmpge_wide`, `svcmpgt`, `svcmpgt_wide`, `svcmple`, `svcmple_wide`, `svcmplt`, `svcmplt_wide`, and the start of `svcmpne`.

## Control Flow

The chunk has no runtime control flow. Its control-flow effect is indirect:

- JSON deserialization must succeed before downstream tools can inspect individual intrinsics.
- `stdarch-verify` loads `arm_intrinsics.json`, removes `[` and `]` from ACLE names, parses argument and return types, and compares the resulting signature map against Rust ARM intrinsic declarations.
- The verifier treats `instructions` as advisory metadata. Current code only keeps the first mnemonic from the first listed instruction sequence, and a larger instruction-checking block is disabled because ACLE instruction listings are not always a stable compiler-output oracle.
- `crates/intrinsic-test` also deserializes this JSON with strict field handling before filtering for Neon records. These SVE/SVE2 records are not selected by that parser's Neon filter, but malformed fields in this chunk can still break whole-file parsing.

The repeated `_m`, `_x`, and `_z` variants encode ACLE predication behavior in data rather than code. `_m` forms typically use tied destination/source registers, `_x` forms allow destructive/tied operation where appropriate, and `_z` forms frequently list `MOVPRFX` plus the operation to model zeroing behavior.

## State

This chunk defines immutable reference data only:

- No mutable state, allocation, I/O, or side effects are present in the source slice.
- State-like invariants are encoded structurally: record order, normalized name spelling, argument order, register-preparation strings, and instruction alternatives.
- All overlapping records are A64-only SVE/SVE2 records. Parsed counts from overlapping objects are 364 `SVE` records and 123 `SVE2` records.
- Return types are dominated by predicate-returning comparisons (`svbool_t`) and vector-returning arithmetic/bit operations. Scalar returns appear in `svclasta`/`svclastb` style last-active extraction records.

## Dependencies

Visible and inferred dependencies:

- JSON consumers depend on stable field names: `SIMD_ISA`, `name`, `arguments`, `return_type`, `Arguments_Preparation`, `Architectures`, and `instructions`.
- Type parsing depends on known ARM/SVE C type spellings such as `svbool_t`, `svint8_t`, `svuint64_t`, `svfloat16_t`, `float16_t`, and scalar integer types.
- Register metadata depends on ARM notation conventions used throughout the file, including `Pg.*`, `Zop*.*`, `Ztied*.*`, `Zdata.*`, and `[*]` splat markers.
- Architecture metadata depends on downstream handling of `A64`.
- Instruction metadata depends on consumers understanding SVE/SVE2 mnemonics such as `ASR`, `ASRD`, `BCAX`, `BDEP`, `BEXT`, `BGRP`, `BIC`, `BRKA`, `BSL`, `CADD`, `CDOT`, `CMLA`, `CLASTA`, `CLASTB`, `CLS`, `CLZ`, `FCADD`, `FCMLA`, `FCLAMP`, `FCMEQ`, `FCMGE`, `FCMGT`, `FCMLE`, `FCMLT`, `FCMNE`, `CMP*`, `SCLAMP`, and `UCLAMP`.
- Repository consumers visible nearby include `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs`, `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/json_parser.rs`, and the CI wrapper `sources/rust/library/stdarch/ci/intrinsic-test.sh`.

## Risks And Edge Cases

- Boundary risk: line 16346 is not an object boundary. The partial leading record includes only the tail of `svasr_wide[_n_s16]_z`; prior lines are needed for its name, arguments, return type, and most preparation metadata.
- Boundary risk: line 32509 cuts through `svcmpne[_s32]`; later lines are needed for its arguments, return type, register preparation, architecture, and instruction list.
- Schema drift risk: `intrinsic-test` uses strict deserialization for its ARM JSON parser. Adding unexpected keys, changing capitalization, or altering value shapes can break parsing before any per-ISA filtering.
- Name normalization risk: bracketed names are later normalized by removing `[` and `]`. Any change to bracket placement can alter generated lookup keys, for example turning `svcmpge[_n_s32]` into a different Rust-facing name.
- Instruction metadata risk: many entries list multiple legal instruction sequences or `MOVPRFX` prefixes. Consumers that assume one instruction per intrinsic may under-approximate the accepted forms.
- Register-preparation risk: tied-register annotations and element-width suffixes are semantically significant. Changing `Zop1.S|Ztied1.S`, `Pg.H`, or `Zop2.D[*]` can change verification constraints even if the C signature is unchanged.
- Comparison alias risk: less-than/less-equal families often encode compare-against-reversed or unsigned aliases through `CMPGE`/`CMPHS`, `CMPGT`/`CMPHI`, `CMPLE`/`CMPLS`, `CMPLT`/`CMPLO`, and floating-point `FCM*` variants. Manual edits can accidentally swap signed, unsigned, and floating semantics.
- ISA tagging risk: this chunk mixes `SVE` and `SVE2`. Incorrectly tagging SVE2-only families such as `svbcax`, `svbdep`, `svbext`, `svbgrp`, or integer complex arithmetic as plain SVE would overstate availability.

## Unresolved Cross-Chunk References

- The complete `svasr_wide[_n_s16]_z` object begins before this chunk and must be reviewed in the previous chunk for its full signature and metadata.
- The complete `svcmpne[_s32]` object continues after this chunk, and later `svcmpne` variants are outside the range.
- Earlier and later chunks are needed to verify whole-file JSON ordering, duplicate-name handling, and whether all type/ISA families are complete.
- The actual Rust intrinsic declarations compared against these records live outside this JSON file and are surfaced to `stdarch-verify` through generated `arm_functions!` data.
- The source of truth for ACLE semantics and instruction alternatives is external to this chunk; this data file records those semantics but does not explain how they were generated or validated.
