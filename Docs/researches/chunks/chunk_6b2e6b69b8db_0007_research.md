# Chunk Research: chunk_6b2e6b69b8db_0007

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 96917-113094

## Scope

This chunk is a data-only slice of the ARM intrinsic metadata JSON used by Rust `stdarch`. It contains SVE and SVE2 intrinsic records, not Rust executable code. Each complete record describes an intrinsic name template, C-style argument list, return type, argument-to-register/immediate preparation metadata, architecture tags, and one or more acceptable instruction sequences.

The requested range intersects 417 top-level JSON objects, 416 of which are fully contained. The first intersecting object, `svmin[_u32]_z`, begins before the chunk at line 96890; this chunk starts inside its `instructions` array at line 96917. The last complete object in the requested range is `svmul[_n_u8]_x` ending at line 113094. The next object, `svmul[_n_u8]_z`, starts at line 113095 and is outside this chunk.

All intersecting records target `"Architectures": ["A64"]`. The ISA split visible in this chunk is 289 SVE records and 128 SVE2 records.

## APIs And Data Surface

The source file's public surface is the intrinsic metadata schema consumed by repository tooling:

- `SIMD_ISA`: `"SVE"` or `"SVE2"` in this chunk.
- `name`: Arm intrinsic spelling template, with type suffixes in brackets such as `svmla[_f32]_m`; repository parsers remove `[` and `]` for the concrete Rust-facing name comparison.
- `arguments`: C-style argument declarations such as `svbool_t pg`, `svfloat32_t op1`, scalar `_n` operands such as `float32_t op3`, and lane immediates such as `uint64_t imm_index`.
- `return_type.value`: vector, scalar, or predicate return type.
- `Arguments_Preparation`: per-argument metadata mapping names like `op1`, `op2`, `op3`, `op`, and `pg` to abstract registers, tied operands, scalar splat forms, or empty immediate metadata.
- `Architectures`: all visible records are AArch64-only.
- `instructions`: one or more valid mnemonic sequences. Many predicated forms allow either a direct instruction or `MOVPRFX` followed by the operation.

Visible intrinsic families are:

- Min/reduction families: partial `svmin[_u32]_z`, `svmin` unsigned u64/u8 variants, `svminnm`, `svminnmp`, `svminnmv`, `svminp`, and `svminv`.
- Fused multiply-add/subtract families: `svmla`, `svmla_lane`, `svmlalb`, `svmlalb_lane`, `svmlalt`, `svmlalt_lane`, `svmls`, `svmls_lane`, `svmlslb`, `svmlslb_lane`, `svmlslt`, and `svmlslt_lane`.
- Matrix and widening/move families: `svmmla`, `svmov[_b]_z`, `svmovlb`, and `svmovlt`.
- Multiply-subtract and multiply families: `svmsb` and `svmul` through `svmul[_n_u8]_x`.

The main suffix dimensions are:

- Predication policy suffixes `_m`, `_x`, and `_z` for many SVE vector forms.
- Scalar operand marker `_n_...`, where an operand is a scalar C type but the preparation uses a vector lane/splat-like register notation such as `Zop2.S[*]` or `Zop3.H[*]`.
- Lane forms with `imm_index`, present on `svmla_lane`, `svmlalb_lane`, `svmlalt_lane`, `svmls_lane`, `svmlslb_lane`, and `svmlslt_lane`.
- Bottom/top half widening forms with `b` and `t` suffixes, such as `svmlalb`, `svmlalt`, `svmlslb`, `svmlslt`, `svmovlb`, and `svmovlt`.

## Control Flow

There is no runtime control flow in this JSON fragment. The effective control flow is in consumers that parse and validate it:

1. The JSON is parsed as a vector of intrinsic records.
2. Tooling filters or matches records by intrinsic name, ISA, target architecture, and argument/return signatures.
3. `Arguments_Preparation` is interpreted into constraints only when it encodes immediate bounds; register-only and empty records do not become test constraints.
4. `instructions` supplies acceptable assembly mnemonic alternatives for generated tests or verification expectations, including `MOVPRFX`-prefixed alternatives.

Within the data, `_m`, `_x`, and `_z` suffixes encode the predication behavior expected by the Arm intrinsic contract. The data expresses these differences through tied operands and instruction alternatives:

- `_m` forms commonly tie inactive lanes to `op1` using `Ztied1.*`.
- `_x` forms often allow both first and second operands to be tied, for example `Zop2.S|Ztied2.S`.
- `_z` forms generally use untied `Zop1.*` plus `MOVPRFX` alternatives, indicating zeroing behavior is implemented by prefixing or by a non-destructive destination setup.

Multiply-add/subtract families also expose alternative code-generation paths. For example, `svmla` entries can list `FMLA`/`MLA`, destructive `FMAD`/`MAD` alternatives, and `MOVPRFX` plus the operation. `svmls` and `svmsb` mirror that shape with `FMLS`/`MLS`, `FMSB`/`MSB`, and prefixed alternatives.

## State Represented

The chunk represents declarative state used by the standard-library architecture support tooling:

- Intrinsic identity state: name templates for SVE/SVE2 APIs.
- Type state: vector and scalar C types, including `svbool_t`, `svfloat{16,32,64}_t`, signed and unsigned integer vector types, scalar float/int types, and scalar return reductions.
- Operand preparation state: predicate register classes `Pg.B/H/S/D`, vector operand register classes `Zop*`, tied destination/source forms `Ztied*`, scalar-lane forms marked with `[*]`, and empty metadata for some immediates.
- Instruction-selection state: mnemonic alternatives for each intrinsic, including normal and `MOVPRFX`-prefixed sequences.
- Architecture gating state: all records in this chunk are A64, with the ISA field deciding whether the intrinsic is SVE or SVE2.

The source itself stores no mutable runtime state. Any mutable behavior appears only after consumers convert this metadata into tests, signature verification, generated calls, or instruction assertions.

## Dependencies

Direct repository dependencies visible for this chunk include:

- `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/json_parser.rs`, which deserializes this schema. It defines `JsonIntrinsic`, accepts `Arguments_Preparation` as a map, parses register/immediate/empty argument preparation variants, removes brackets from `name`, converts C types to `ArmIntrinsicType`, and marks arguments whose names start with `imm` as constant.
- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs`, which includes `../../../intrinsics_data/arm_intrinsics.json`, parses the full file, and verifies Rust intrinsic signatures against the Arm metadata. The same test notes that many SVE runtime tests are handled by the intrinsic-test tool rather than direct per-function runtime tests.
- `sources/rust/library/stdarch/ci/intrinsic-test.sh`, which runs `cargo run --bin intrinsic-test -- intrinsics_data/arm_intrinsics.json` for non-x86 targets.
- `sources/rust/library/stdarch/vendor.yml`, which lists `intrinsics_data/arm_intrinsics.json` as a vendored data artifact.

The data also depends semantically on Arm's SVE and SVE2 intrinsic specifications and instruction mnemonics. Instruction names visible here include `UMIN`, `FMINNM`, `FMINNMP`, `FMINNMV`, `FMINP`, `SMINP`, `UMINP`, `FMINV`, `SMINV`, `UMINV`, `FMLA`, `FMAD`, `MLA`, `MAD`, `FMLALB`, `SMLALB`, `UMLALB`, `FMLALT`, `SMLALT`, `UMLALT`, `FMLS`, `FMSB`, `MLS`, `MSB`, `FMLSLB`, `SMLSLB`, `UMLSLB`, `FMLSLT`, `SMLSLT`, `UMLSLT`, `FMMLA`, `SMMLA`, `UMMLA`, `AND`, `SSHLLB`, `USHLLB`, `SSHLLT`, `USHLLT`, `FMUL`, and `MUL`.

## Risks And Invariants

- Chunk boundary risk: the requested start line is inside `svmin[_u32]_z`, so a per-file summary must merge the pre-chunk `SIMD_ISA`, `name`, arguments, return type, and operand preparation for that object with this chunk's instruction tail.
- Chunk boundary risk: `svmul[_n_u8]_z` begins immediately after the chunk and completes the visible `_m`, `_x`, `_z` trio for `svmul[_n_u8]`; it is not part of this report's covered records.
- Schema fidelity is critical. `json_parser.rs` uses `serde(deny_unknown_fields)` on several nested types, so unexpected fields in return or argument preparation entries can fail parsing.
- Name-template normalization is bracket-sensitive. Consumers remove `[` and `]`; a malformed template such as an omitted bracket can silently change the normalized intrinsic name or prevent matching.
- Register preparation encodes semantics that are easy to lose in refactors: `Zop*` versus `Ztied*`, element suffix `.B/.H/.S/.D`, predicate suffixes, and scalar `[*]` forms all matter for generated checks.
- `Arguments_Preparation` entries for `imm_index` lane operands in this chunk are empty objects. The intrinsic-test parser treats names starting with `imm` as const arguments, but no min/max range is provided by these entries, so lane-index range validation must come from other type/signature rules or external knowledge.
- Instruction alternatives are ordered data, not just a set. Some records intentionally repeat the same mnemonic alternative multiple times to represent distinct operand encodings; deduplicating `instructions` could erase encoding coverage.
- SVE and SVE2 are mixed. Several lane/widening families are SVE2 while adjacent arithmetic families are SVE. Misclassifying `SIMD_ISA` would affect feature gating and test expectations.
- `_m`, `_x`, and `_z` variants often share signatures but differ in tied operands and instruction alternatives. Treating them as interchangeable would risk incorrect inactive-lane behavior.
- Floating `minnm`/multiply-add forms and integer min/multiply forms share family shapes but differ in NaN behavior, signedness, widening, and mnemonic choices; type suffixes must remain coupled to the instruction family.

## Unresolved Cross-Chunk References

- Lines before 96917 are required to fully describe `svmin[_u32]_z`, whose object starts at line 96890 and whose instruction array continues into this chunk.
- Lines after 113094 are required to describe `svmul[_n_u8]_z`, the missing zeroing variant after the contained `svmul[_n_u8]_m` and `svmul[_n_u8]_x` records.
- Earlier chunks likely contain the start of the `svmin` family for other unsigned widths and signed/floating min variants; this chunk only contains the tail of `svmin` plus following min families.
- Later chunks likely contain non-scalar `svmul` integer vector forms or subsequent intrinsic families after `svmul[_n_u8]_z`.
- The JSON metadata does not reveal the Rust module locations of each intrinsic implementation. Those live in `stdarch` Rust source and generated macro code outside this chunk.
- The metadata does not encode every immediate bound for lane forms visible here, despite carrying `imm_index` arguments. Valid lane ranges require consumer logic, Arm specification tables, or adjacent generated metadata outside this chunk.
