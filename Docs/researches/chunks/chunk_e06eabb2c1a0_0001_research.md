# Chunk Research: chunk_e06eabb2c1a0_0001

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 1-16345

## Scope

This chunk is the opening slice of the Arm intrinsics metadata JSON used by Rust's `stdarch` tooling. The file is a top-level JSON array of intrinsic records; each record describes one Arm ACLE/NEON/SVE intrinsic name, C-style arguments, return type, register preparation metadata, supported architectures, and instruction mnemonic alternatives.

Within lines 1-16345, 493 records start. The first 492 records are complete in this chunk; the last record starts at line 16340 and continues past the requested range. The visible records break down as:

- 8 `Neon` CRC32 records, `__crc32b` through `__crc32w`, for A32 and A64.
- 194 `SVE2` records covering absolute difference/accumulate, long/wide add, ADCL, pairwise add, and AES families.
- 291 `SVE` records covering absolute difference, absolute value, absolute compare, add, address generation, logical AND/reduction, arithmetic shift right, and the start of wide arithmetic shift right.

The chunk begins at the JSON array opener and the `__crc32b` record. It ends inside `svasr_wide[_n_s16]_z`: line 16345 is still in that record's argument list, so its return type, register preparation, architecture, instructions, and closing braces are outside this chunk.

## Data Shape And APIs

Every record starting in this range uses the same schema:

- `SIMD_ISA`: one of `Neon`, `SVE`, or `SVE2`.
- `name`: ACLE intrinsic name pattern. Bracketed suffixes, such as `svabd[_f32]_m`, are later normalized by consumers by removing `[` and `]`, producing Rust-facing keys like `svabd_f32_m`.
- `arguments`: C declaration fragments such as `svbool_t pg`, `svint16_t op1`, `uint32_t b`, or scalar immediate-style forms like `uint16_t op2`.
- `return_type.value`: C type string for the result. This chunk includes scalar integer/float returns, vector returns (`svint*`, `svuint*`, `svfloat*`), and predicate returns (`svbool_t`).
- `Arguments_Preparation`: per-argument metadata keyed by argument name. In this range the visible entries are register mappings only; no immediate min/max constraints appear in the starting records.
- `Architectures`: `["A32", "A64"]` for the 8 CRC32 Neon records and `["A64"]` for all visible SVE/SVE2 records.
- `instructions`: a list of acceptable instruction sequences. A sequence may be one mnemonic, such as `["SABA"]`, or a multi-instruction form such as `["MOVPRFX", "ASR"]`.

The main API surface represented here is declarative, not executable. The records describe intrinsic signatures and instruction expectations consumed by repository tools. The data names are still C/ACLE names, not final Rust function definitions.

## Intrinsic Families In This Chunk

The ordered families visible in the range are:

- Lines 2-225: `Neon` CRC32/CRC32C scalar checksum intrinsics `__crc32*`, mapping to `CRC32B`, `CRC32H`, `CRC32W`, `CRC32X`, and CRC32C variants.
- Lines 226-1625: `SVE2` absolute difference accumulate and long accumulate variants: `svaba`, `svabalb`, and `svabalt`.
- Lines 1626-4671: `SVE`/`SVE2` absolute difference families: predicated `svabd` forms, scalar `_n_` forms, integer/floating variants, and SVE2 long bottom/top forms `svabdlb`/`svabdlt`.
- Lines 4672-5329: `SVE` absolute value `svabs` for floating and signed integer vectors, with `_m`, `_x`, and `_z` predicate behaviors.
- Lines 5330-6073: `SVE` absolute comparison aliases `svacge`, `svacgt`, `svacle`, and `svaclt`, including vector and scalar `_n_` forms.
- Lines 6074-6965: `SVE2` adjacent accumulate and carry add families: `svadalp`, `svadclb`, and `svadclt`.
- Lines 6966-11830: `SVE`/`SVE2` add families: predicated `svadd`, scalar `_n_` variants, reduction/accumulating `svadda`, SVE2 narrow high/long/wide add families `svaddhnb`, `svaddhnt`, `svaddlb`, `svaddlbt`, `svaddlt`, and pairwise `svaddp`.
- Lines 11831-12127: `SVE` vector add reductions `svaddv`.
- Lines 12128-12775: `SVE2` wide add bottom/top families `svaddwb` and `svaddwt`.
- Lines 12776-13207: `SVE` address-generation helpers `svadrb`, `svadrh`, `svadrw`, and `svadrd` with base/index/offset naming.
- Lines 13208-13313: `SVE2` AES helpers `svaesd`, `svaese`, `svaesimc`, and `svaesmc`.
- Lines 13314-15372: `SVE` logical AND and AND-reduction forms `svand`, `svand_n`, and `svandv`, including predicate `svand[_b]_*`.
- Lines 15373-16268: `SVE` arithmetic shift right `svasr` for vector and scalar shift counts, with `_m`, `_x`, and `_z` predicate modes.
- Lines 16269-16345: start of `SVE` wide arithmetic shift right `svasr_wide[_n_s16]_*`; `_m` and `_x` are complete, `_z` is only partially visible.

Instruction mnemonics visible in this slice include `CRC32*`, `SABA`/`UABA`, `SABALB`/`UABALB`, `SABALT`/`UABALT`, `FABD`, `SABD`/`UABD`, `ABS`/`FABS`, `FACGE`, `FACGT`, `SADALP`/`UADALP`, `ADCLB`, `ADCLT`, `ADD`, `FADD`, `FADDA`, `ADDP`, `FADDP`, `SADDV`/`UADDV`, `FADDV`, `SADDWB`/`UADDWB`, `SADDWT`/`UADDWT`, `ADR`, `AESE`, `AESD`, `AESMC`, `AESIMC`, `AND`, `ANDV`, `ASR`, `ASRR`, and `MOVPRFX`.

## Control Flow

There is no runtime control flow inside this JSON chunk. The effective control flow is in consumers:

1. `intrinsic-test` opens `intrinsics_data/arm_intrinsics.json`, deserializes the full array, filters for `SIMD_ISA == "Neon"`, normalizes names by stripping brackets, converts C types to `ArmIntrinsicType`, converts `Arguments_Preparation` immediate metadata into constraints when present, and stores architecture tags.
2. `stdarch-verify` includes the full JSON with `include_bytes!`, deserializes all records, normalizes names by stripping brackets, parses return and argument C types into its local `Type` model, records const/immediate arguments from declaration text, and inserts records into a `HashMap` by normalized name.
3. Verification compares generated Rust function metadata against the JSON-derived signature map. Instruction checking is intentionally weak: the parser keeps only the first mnemonic of the first listed instruction sequence, and the deeper instruction comparison branch is disabled.

For this chunk specifically, only the 8 `Neon` CRC32 records participate in the runtime sampling path of `intrinsic-test`, because that parser filters out SVE and SVE2. The SVE/SVE2 records primarily feed `stdarch-verify` signature/name/type checks.

## State And Data Semantics

This chunk introduces no mutable program state. Its state is static metadata:

- Type state is encoded as C strings and must be recognized by the consumer type parsers. The visible SVE types include `svbool_t`, `svint8_t`/`svint16_t`/`svint32_t`/`svint64_t`, `svuint8_t`/`svuint16_t`/`svuint32_t`/`svuint64_t`, and `svfloat16_t`/`svfloat32_t`/`svfloat64_t`.
- Predicate behavior is encoded in names (`_m`, `_x`, `_z`) plus `svbool_t pg` arguments and predicate register mappings such as `Pg.B`, `Pg.H`, `Pg.S`, and `Pg.D`.
- Tied or destructive operand behavior is encoded in register strings like `Zop1.H|Ztied1.H`, `Zop1.S|Ztied1.S`, and `Zop1.D|Ztied1.D`.
- Scalar duplication or lane-wide scalar use is suggested by register strings with `[*]`, such as `Zop2.H[*]`, `Zop2.S[*]`, and `Zop2.D[*]`.
- Architecture availability is explicit. CRC32 entries are both A32 and A64; all SVE/SVE2 entries visible here are A64-only.

All visible `Arguments_Preparation` values in records starting in this chunk are register mappings. Downstream parsers support immediate ranges too, but this range does not exercise that metadata shape.

## Dependencies

Direct repository consumers and related dependencies visible from the codebase:

- `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/json_parser.rs` defines the strict deserialization shape for the runtime intrinsic-test tool. It uses `serde`, `serde_json`, `ArgPrep`, `Constraint`, `Argument`, `ArgumentList`, and `ArmIntrinsicType`.
- `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/mod.rs` calls `get_neon_intrinsics`, sorts/dedups records, filters unsupported return/argument categories, applies skip lists, and uses architecture tags to omit A64-only entries on A32 targets.
- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs` defines a separate JSON parser for full-file signature verification, including SVE/SVE2 type parsing and name normalization.
- `sources/rust/library/stdarch/ci/intrinsic-test.sh` invokes `intrinsic-test` with `intrinsics_data/arm_intrinsics.json` for non-x86 targets.
- `sources/rust/library/stdarch/vendor.yml` lists `intrinsics_data/arm_intrinsics.json` as vendored data.
- External semantic dependency: the record contents mirror Arm ACLE/intrinsics documentation and instruction names. The repository code treats this JSON as authoritative reference metadata for signatures and listed instructions.

The JSON itself has no imports, but changing field names, type strings, or metadata shapes must remain compatible with both Rust parser implementations.

## Risks And Edge Cases

- The range ends mid-record. Any chunk-local JSON parser limited exactly to lines 1-16345 will see invalid JSON and an incomplete `svasr_wide[_n_s16]_z` record.
- Name normalization removes only square brackets. Families with embedded bracketed type placeholders and suffixes must still match generated Rust names after that simple transform; typo-level differences would surface as missing definitions in `stdarch-verify`.
- `serde(deny_unknown_fields)` is used in the intrinsic-test Arm parser's nested structs/enums. Adding unknown fields to return types or argument-preparation shapes can break that tool even if the verifier parser would ignore them.
- The verifier parser keeps only the first instruction of the first instruction sequence, so multi-sequence entries involving `MOVPRFX`, fallback instruction choices, or `ASR` versus `ASRR` are not fully checked.
- SVE/SVE2 records in this chunk are A64-only. If an architecture tag is accidentally changed to include A32, downstream filtering and generated API expectations can become wrong.
- Register strings carry important semantics but are mostly opaque to the visible Rust parsers. A malformed register name may deserialize successfully while still being semantically wrong relative to Arm ACLE documentation.
- Predicate mode suffixes `_m`, `_x`, and `_z` have distinct inactive-lane behavior in SVE. The JSON expresses these through names and register/tied operand patterns, but the chunk does not contain executable behavior to validate that distinction.
- Scalar `_n_` records rely on argument type and register metadata to distinguish duplicated scalar operands from vector operands. Mistakes here can pass basic type parsing while misrepresenting the intended instruction form.
- The first 8 CRC32 records are the only visible records in this chunk used by the runtime `intrinsic-test` Neon filter; most of the chunk depends on separate verification coverage rather than generated runtime tests.

## Unresolved Cross-Chunk References

- The `svasr_wide[_n_s16]_z` record starts at line 16340 but continues beyond line 16345. Its full return type, preparation metadata, architecture, instruction sequences, and closing delimiter must be read in the next chunk.
- Later `svasr_wide` element sizes and additional SVE/SVE2 families are outside this chunk.
- Earlier context is not needed for the JSON array opener, but full-file validity depends on the closing array and all subsequent records.
- Generated Rust definitions corresponding to these JSON records are outside this file, mainly under `core_arch` generated Arm/SVE modules.
- The data-generation or vendoring process that produced `arm_intrinsics.json` is not present in this chunk; only consumer references are visible elsewhere in the repository.
- Full instruction semantics, target-feature gating, and run-time behavior are external to this metadata and require cross-checking against generated Rust code and Arm ACLE documentation.
