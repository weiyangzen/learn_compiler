# Chunk Research: chunk_18fe1dc0c4c9_0010

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 145455-161686

## Scope

This chunk is a JSON data segment from the Rust `stdarch` ARM intrinsic metadata table. It describes SVE and SVE2 intrinsic records used by verification and intrinsic-test tooling. The range starts inside the tail of `svqsub[_u8]_z`, then contains complete records from `svqsubr[_n_s16]_m` through `svrsubhnt[_u16]`, and ends inside the `Arguments_Preparation` map for `svrsubhnt[_u32]`.

The visible records are data-only metadata. They define no Rust functions directly and contain no executable code, but each record acts as an API contract for an intrinsic name, typed arguments, return type, architecture availability, operand/register preparation, immediate constraints, and expected instruction sequences.

Major intrinsic families visible in the complete records include:

- Saturating reverse subtract: `svqsubr` scalar-immediate and vector forms for signed and unsigned integer lanes, with `_m`, `_x`, and `_z` predication variants.
- Saturating narrowing/extracting conversions: `svqxtnb`, `svqxtnt`, `svqxtunb`, and `svqxtunt`.
- Rounding add/subtract high-narrow bottom/top forms: `svraddhnb`, `svraddhnt`, `svrsubhnb`, and the start of `svrsubhnt`.
- Bit and byte/order manipulation: `svrax1`, `svrbit`, `svrev`, `svrev_b*`, `svrevb`, `svrevd`, `svrevh`, and `svrevw`.
- Predicate first-fault read: `svrdffr` and `svrdffr_z`.
- Reciprocal and reciprocal-square-root estimates/steps: `svrecpe`, `svrecps`, `svrecpx`, `svrsqrte`, and `svrsqrts`.
- Reinterpret casts across SVE vector element types: `svreinterpret_<dest>[_<src>]`.
- Floating rounding modes: `svrinta`, `svrinti`, `svrintm`, `svrintn`, `svrintp`, `svrintx`, and `svrintz`.
- Rounding shift and rounding shift-right families: `svrshl`, `svrshr`, `svrshrnb`, `svrshrnt`, and `svrsra`.

## APIs And Data Defined

Each complete intrinsic entry is a JSON object with the common schema:

- `SIMD_ISA`: mostly `SVE2`, with some `SVE` records for base SVE operations such as `svrbit`, `svrdffr`, floating reciprocal operations, reinterpret casts, reverse operations, and floating rounding.
- `name`: the public intrinsic spelling pattern, including bracketed type suffix placeholders and predication suffixes.
- `arguments`: ordered C-style ACLE argument types, such as `svbool_t pg`, `svint16_t op1`, `int16_t op2`, or `uint64_t imm3`.
- `return_type.value`: the intrinsic result type.
- `Arguments_Preparation`: operand constraints and lowering hints, primarily register classes like `Zop1.H`, `Ztied1.S`, `Pg.D`, `Pop.B`, `Preg1`, or immediate bounds.
- `Architectures`: all visible records list `A64`.
- `instructions`: expected instruction mnemonics or instruction sequences, except for `svreinterpret_*` records, which intentionally omit an instruction list because they are type reinterpretations.

The chunk exposes 576 visible `name` lines. Of those, the final `svrsubhnt[_u32]` record is incomplete in this range; the preceding 575 named records are complete after the initial partial tail record.

Important record groups and instruction mappings:

- `svqsubr` maps signed forms to `SQSUBR`/`SQSUB` and unsigned forms to `UQSUBR`/`UQSUB`. Scalar-immediate forms use register splat markers such as `Zop2.H[*]`; vector forms use plain `Zop2.H`/`.S`/`.D`/`.B`.
- `_m` variants generally include an inactive/tied destination operand or tied first operand and may list `MOVPRFX` before the arithmetic instruction. `_x` variants usually tie live operands and may include alternate direct instruction sequences. `_z` variants typically use untied input registers and `MOVPRFX` plus the operation to materialize zeroing behavior.
- `svqxtnb`/`svqxtnt` use `SQXTNB`/`SQXTNT` or `UQXTNB`/`UQXTNT`; signed-to-unsigned narrowing uses `SQXTUNB`/`SQXTUNT`. Top-half forms take an `even` vector tied as `Ztied.B`, `Ztied.H`, or `Ztied.S`.
- `svraddhnb`/`svraddhnt` and `svrsubhnb`/`svrsubhnt` map to `RADDHNB`, `RADDHNT`, `RSUBHNB`, and `RSUBHNT`. `_n_` forms splat scalar operands with `[*]`; top-half forms tie the `even` input.
- `svrbit` uses `RBIT` under predication, while `svrev*` variants use `REV`, `REVB`, `REVD`, `REVH`, or `REVW` depending on element grouping and return type. Predicate reverse forms use `Pop.*` preparation rather than `Zop.*`.
- `svrecpe`/`svrsqrte` floating variants map to `FRECPE`/`FRSQRTE`; unsigned `u32` predicated variants map to `URECPE`/`URSQRTE`. `svrecps` and `svrsqrts` map to `FRECPS` and `FRSQRTS`.
- `svreinterpret_*` records define type-level casts among `f16`, `f32`, `f64`, signed integer, and unsigned integer vector types. They have no `Arguments_Preparation` or `instructions` field in the visible schema.
- `svrshl` vector and scalar-immediate forms map to `SRSHL`/`URSHL`; `svrshr` immediate predicated forms map to `SRSHR`/`URSHR`; `svrshrnb`/`svrshrnt` map to `RSHRNB`/`RSHRNT`; `svrsra` maps to `SRSRA`/`URSRA`.

## Control Flow

There is no runtime control flow inside this JSON chunk. Control flow is implicit in how external tooling parses the array:

1. The whole `arm_intrinsics.json` file is parsed as a list of intrinsic records.
2. Each record's `name`, argument list, return type, `SIMD_ISA`, and `Architectures` fields select the intrinsic signature and target feature requirements.
3. `Arguments_Preparation` tells the test or verifier how to bind typed operands to architectural operand classes, including predicate lanes, tied destination/source registers, inactive vectors, splatted scalar operands, and immediates.
4. `instructions` lists one or more acceptable instruction patterns for code generation or checking. Some entries use multi-instruction forms such as `MOVPRFX` plus an operation to model predicated merge/zero behavior.
5. Reinterpret records bypass instruction matching because their semantics are type-level bitcasts rather than explicit SVE instructions.

The visible `_m`, `_x`, and `_z` suffixes encode predication policy. In this metadata, that policy appears through argument shape and register preparation rather than through procedural branches.

## State And Data Effects

The chunk itself has no mutable state. Its data affects downstream generated tests and verification expectations:

- Vector lane state is modeled through types and register classes: `.B`, `.H`, `.S`, and `.D` correspond to 8-, 16-, 32-, and 64-bit element widths.
- Predicate state is modeled with `svbool_t` arguments prepared as `Pg.*`, `Pop.*`, or `Preg1`, depending on whether the instruction consumes vector predicates or predicate registers directly.
- Tied operands such as `Zop1.H|Ztied1.H`, `Zinactive.S|Ztied.S`, and `Ztied.B` are part of the expected register-allocation state for instructions whose destination must alias an input or preserve inactive lanes.
- Scalar-immediate splats are modeled by registers with `[*]`, such as `Zop2.S[*]`, meaning the scalar argument is prepared as a replicated vector operand for instruction matching.
- Immediate state is constrained with `minimum` and `maximum` fields. Visible shift counts use width-specific bounds, for example 1-8 for byte lanes, 1-16 for halfword lanes, 1-32 for word lanes, and 1-64 for doubleword lanes. Narrowing shift counts use the destination-width ranges such as 1-8, 1-16, or 1-32.
- The chunk distinguishes base `SVE` and `SVE2`; consumers must not treat all records in this range as requiring the same target feature.

## Dependencies

Known local consumers and metadata dependencies:

- `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/json_parser.rs` defines the serde field mapping for keys such as `SIMD_ISA` and `Arguments_Preparation`.
- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs` includes `intrinsics_data/arm_intrinsics.json` for ARM intrinsic verification.
- `sources/rust/library/stdarch/ci/intrinsic-test.sh` passes `intrinsics_data/arm_intrinsics.json` to the `intrinsic-test` binary in CI.
- `sources/rust/library/stdarch/vendor.yml` lists `intrinsics_data/arm_intrinsics.json`, indicating this file is vendored/generated upstream data.
- Correct interpretation depends on Arm ACLE/SVE naming conventions, SVE/SVE2 instruction semantics, and the parser's model of register-preparation strings such as `Zop`, `Ztied`, `Zinactive`, `Pg`, `Pop`, and `Preg1`.

No Rust module, macro, or function is defined by this JSON range directly; the file is an input to tools that generate or validate behavior elsewhere.

## Risks And Invariants

- The requested line range is not a standalone JSON fragment. It starts inside `svqsub[_u8]_z` and ends inside `svrsubhnt[_u32]`, so chunk-local JSON parsing will fail unless adjacent lines are included.
- The schema is mostly regular but not uniform. `svreinterpret_*` records omit instruction and argument-preparation fields, while normal instruction records include them. A consumer must allow these deliberate absences.
- `SIMD_ISA` alternates between `SVE` and `SVE2` within the chunk. Incorrectly bulk-tagging the range as SVE2-only would overconstrain base-SVE intrinsics.
- Tied-register alternatives are semantically important. Removing `Ztied*` alternatives or choosing the wrong tied operand can make generated assembly checks reject valid code or accept invalid lowering.
- `_m`, `_x`, and `_z` variants often share source and return types but differ in inactive-lane behavior and permitted instruction sequences. Deduplicating them by signature alone would lose behavior.
- Several `_x` and `_z` records list instruction alternatives that look reversed or duplicated at a glance, especially `SQSUBR`/`SQSUB`, `UQSUBR`/`UQSUB`, and `MOV`/`REVD` combinations. These should be treated as intentional expected encodings unless checked against the upstream generator.
- Immediate bounds are width-sensitive. Off-by-one changes to `minimum` or `maximum` would silently change which intrinsic calls are considered valid in tests.
- Predicate and vector reverse records use distinct register-preparation namespaces (`Pop.*`, `Preg1`, `Zreg*.Q`, `Zop.*`). A generic parser that assumes only `Zop`/`Pg` operands would miss valid entries.
- This is vendored metadata. Manual edits risk diverging from upstream Arm intrinsic definitions unless regenerated through the expected vendoring path.

## Unresolved Cross-Chunk References

- Previous chunk: required to complete the leading `svqsub[_u8]_z` record, including its `name`, `arguments`, `return_type`, and first part of `Arguments_Preparation`.
- Previous chunk: likely contains the preceding `svqsub` family, needed to compare `svqsub` and `svqsubr` symmetry across all signed/unsigned widths and predication suffixes.
- Next chunk: required to complete `svrsubhnt[_u32]`, whose line-range-visible content stops after `op1` register preparation at line 161686.
- Next chunk: required for the remaining `svrsubhnt[_u64]` record and any following `svr*` intrinsic families, to verify whether the `hnb`/`hnt` signed and unsigned groups are complete and symmetric.
- External parser behavior is outside this chunk; exact validation rules for optional `instructions`, optional `Arguments_Preparation`, immediate constraints, and register-preparation grammar must be checked in `json_parser.rs` and related intrinsic-test code.
