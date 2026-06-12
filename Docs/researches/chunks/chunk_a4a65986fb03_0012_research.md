# Chunk Research: chunk_a4a65986fb03_0012

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 177367-193646

## Scope

This chunk is a generated-style JSON metadata segment for Arm SVE/SVE2 intrinsics in `stdarch`. It contains intrinsic records, not Rust implementations. The visible API surface is the set of Arm C intrinsic names, argument lists, return types, register-preparation metadata, architecture tags, and candidate instruction mnemonics consumed by stdarch verification and intrinsic-test tooling.

The requested range starts inside the `Arguments_Preparation` map for `svstnt1w_scatter[_u64base]_offset[_u64]`, whose full record begins before line 177367. It ends inside the `instructions` array for `svzip1[_s32]`, whose instruction mnemonic and closing object continue after line 193646. Between those partial boundary records, the chunk exposes 561 visible `SIMD_ISA` records: 359 tagged `SVE` and 202 tagged `SVE2`. All visible architecture tags are `A64`.

## API Families

The first complete records continue SVE2 non-temporal scatter stores for 32-bit words: `svstnt1w_scatter...` forms using `svbool_t pg`, vector bases or scalar base pointers, signed/unsigned 64-bit indices or offsets, and signed/unsigned data vectors. These records encode memory-side intrinsics returning `void` and map base, index/offset, data, and predicate operands to AArch64/SVE registers.

Most of the early and middle chunk is subtract metadata. `svsub...` and `svsubr...` cover floating, signed integer, and unsigned integer vector subtraction and reverse subtraction across 8/16/32/64-bit lanes where applicable. The records include vector-vector forms and `_n_` scalar-immediate-like operand forms, with predication suffixes `_m`, `_x`, and `_z`. Instruction alternatives include `SUB`, `SUBR`, `FSUB`, `FSUBR`, `ADD`, `FADD`, and `MOVPRFX` sequences depending on lane type, predication mode, scalar duplication, and operand order.

SVE2 widening/narrowing subtract families appear next: `svsubhnb`, `svsubhnt`, `svsublb`, `svsublbt`, `svsublt`, `svsubltb`, `svsubwb`, and `svsubwt`. These records distinguish signed and unsigned instruction mnemonics such as `SSUBLB`, `USUBLB`, `SSUBLT`, `USUBLT`, `SSUBWB`, and `USUBWT`, with `_n_` scalar variants where present. Return types widen or narrow relative to input lane widths according to the family name.

The chunk also includes SVE2 dot/matrix style integer operations: `svsudot...`, `svusdot...`, lane variants, and `svusmmla[_s32]`. These use `SUDOT`, `USDOT`, and `USMMLA` instruction metadata and generally combine signed/unsigned 8-bit data into signed 32-bit accumulators. Lane forms carry indexed vector operand preparations such as `Zop2.B[*]`.

Table and permutation families include `svtbl`, `svtbl2`, `svtbx`, `svtrn1`, `svtrn2`, `svuzp1`, `svuzp2`, and the beginning of `svzip1`. Tuple table lookups use two-vector tuple argument types for `svtbl2`; transpose/unzip/zip families cover floating, signed, unsigned, and predicate boolean element widths, including quadword forms like `svtrn1q...`, `svtrn2q...`, `svuzp1q...`, and `svuzp2q...`.

Other visible API groups are `svtmad`, `svtsmul`, and `svtssel` floating-point helper families; `svundef`, `svundef2`, `svundef3`, and `svundef4` constructors for undefined SVE vector and tuple values; signed/unsigned/predicate unpack operations `svunpkhi...` and `svunpklo...`; unsigned saturating add `svuqadd...`; predicate-generating loop comparisons `svwhilege`, `svwhilegt`, `svwhilele`, `svwhilelt`; SVE2 read/write hazard predicate generators `svwhilerw` and `svwhilewr`; first-fault register write `svwrffr`; and SVE2 rotate/xor `svxar[_n_*]` forms.

## Control Flow

There is no executable control flow in this JSON slice. The only sequencing is data order: records are sorted lexicographically by intrinsic family and variant, moving from `svstnt1w...` through `svsub...`, `svt...`, `svu...`, `svwhile...`, `svxar...`, and into `svzip1...`.

Runtime or test-time control flow is external. `crates/intrinsic-test/src/arm/json_parser.rs` deserializes the file into `JsonIntrinsic` records, filters Neon for that test path, strips bracket notation from names, parses C-like argument and return type strings, and converts `Arguments_Preparation` entries into register or immediate constraints. `crates/stdarch-verify/tests/arm.rs` includes this JSON and compares documented intrinsic signatures against Rust stdarch functions.

## State and Data Semantics

Each intrinsic record encodes metadata state:

- `SIMD_ISA` selects `SVE` or `SVE2`, which controls feature gating expectations.
- `name` uses Arm ACLE bracket notation, for example `svsub[_n_u32]_x`; consumers commonly remove `[` and `]` to compare against Rust-side names.
- `arguments` are C signature fragments such as `svbool_t pg`, `svuint32_t op1`, `uint32_t op2`, or tuple types like `svuint8x2_t`.
- `return_type.value` is either a vector/predicate/tuple type or `void`.
- `Arguments_Preparation` maps semantic argument names or derived operands such as `indices * 4` to register classes like `Pg.S`, `Zop1.S`, `Zop2.S[*]`, `Xbase`, or tied forms such as `Zop1.S|Ztied1.S`.
- `instructions` gives one or more legal instruction sequences, often including `MOVPRFX` alternatives for zeroing, merging, or tied-destination forms.

The `_m`, `_x`, and `_z` predication suffixes are reflected in register preparation. Merging forms tend to tie the first operand/result, zeroing forms use `MOVPRFX` sequences, and `_x` forms allow broader alternatives because inactive lanes are architecturally unconstrained. Scalar `_n_` variants often prepare the scalar as a lane-broadcast source such as `Zop2.H[*]`, `Zop2.S[*]`, or `Zop2.D[*]`.

## Dependencies

This data depends on the Arm ACLE intrinsic naming scheme, SVE/SVE2 type names, AArch64 register class conventions, and Arm instruction mnemonics. The JSON file is listed in `sources/rust/library/stdarch/vendor.yml`, included by `stdarch-verify`, and parsed by intrinsic-test support code. The chunk itself has no imports, but its schema must continue matching the serde structs that expect fields such as `SIMD_ISA`, `name`, `arguments`, `return_type`, `Arguments_Preparation`, `Architectures`, and optional `instructions`.

The register-preparation strings are not self-validating in this file. Their meaning is supplied by downstream parser and test logic plus Arm architecture documentation. Likewise, the instruction arrays document acceptable lowering patterns but do not implement lowering inside this JSON.

## Risks

The main risk is generated-data drift: an incorrect type string, lane width suffix, tied-register annotation, predicate width, or instruction alternative can make signature verification or generated intrinsic tests disagree with Arm documentation and Rust wrappers. Because many families differ only by lane width, signedness, or predication mode, copy-generation mistakes are easy to miss in review.

Boundary records are incomplete in this chunk. Any per-file report must merge adjacent chunks before claiming full coverage of `svstnt1w_scatter[_u64base]_offset[_u64]` or `svzip1[_s32]`.

Several records intentionally list multiple instruction alternatives, including algebraically related substitutions such as `SUB` versus `ADD`, `FSUB` versus `FADD`, and `SUBR`/`FSUBR` alternatives. Consumers must interpret these as acceptable codegen/test patterns, not as ordered executable behavior.

`svundef*` records have no `instructions` or `Arguments_Preparation`; this appears intentional because they model undefined vector values rather than a concrete instruction. Parsers and validators must allow these optional fields.

## Unresolved Cross-Chunk References

The full record for `svstnt1w_scatter[_u64base]_offset[_u64]` begins before line 177367. This chunk only includes the tail of its `Arguments_Preparation`, `Architectures`, and `instructions` fields.

Earlier `svstnt1w` scatter variants and the preceding store-family context are outside the lower boundary. They are needed to confirm whether all base/index/offset combinations are represented consistently.

The `svzip1[_s32]` record continues after line 193646. This chunk includes its name, arguments, return type, register preparation, architecture tag, and start of the `instructions` array, but not the visible `ZIP1` mnemonic or closing object.

Later `svzip1` variants, including at least `svzip1[_s64]` and likely the rest of the signed/unsigned/predicate family, are outside the upper boundary.
