# Chunk Research: chunk_0b1fa77de3cf_0008

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 113095-129318

## Scope

This chunk is a contiguous slice of the generated ARM intrinsics metadata JSON used by Rust `stdarch`. The range starts at the beginning of the `svmul[_n_u8]_z` object and ends inside the `svqadd[_u16]_m` object, immediately after its `return_type` value. Within the requested line range there are 475 intrinsic names visible: 474 complete JSON objects and one partial trailing object.

All visible records are SVE-family entries for AArch64. A structured pass over the visible names shows 342 `SVE` records and 133 `SVE2` records. The chunk covers multiplication, logical/predicate operations, negated floating-point fused operations, prefetch operations, predicate generation/tests, saturating absolute value, and the beginning of saturating add.

## APIs And Data Contract

The file is a top-level JSON array of intrinsic descriptors. Each descriptor in this chunk follows the same schema:

- `SIMD_ISA`: ISA family, here `SVE` or `SVE2`.
- `name`: Arm intrinsic spelling with bracketed optional type fragments such as `svmul[_s16]_m`; consumers strip `[` and `]` when comparing or generating names.
- `arguments`: C-style argument declarations, including vector types, predicates, scalar immediates, pointers, and `enum svprfop`.
- `return_type.value`: C-style return type, including vector types, `svbool_t`, scalar reduction returns, `bool`, and `void`.
- `Arguments_Preparation`: register binding metadata and immediate constraints keyed by argument name or by derived address expressions such as `index * 8`.
- `Architectures`: all visible records list `A64`.
- `instructions`: one or more accepted instruction sequences. These are mostly single opcodes or `MOVPRFX` plus an opcode for predicated destructive forms.

The local parser in `crates/intrinsic-test/src/arm/json_parser.rs` deserializes this shape with `serde`, denies unknown fields for parsed structs, converts `Arguments_Preparation` immediate min/max entries into test constraints, and marks arguments whose names start with `imm` as constants. The verification test in `crates/stdarch-verify/tests/arm.rs` includes this whole JSON file and checks Rust signatures against the parsed Arm reference metadata.

## Visible Intrinsic Families

The chunk contains these consecutive families:

- `svmul` at lines 113095-114291: tail of scalar-by-vector unsigned multiply (`svmul[_n_u8]_z`), then signed/unsigned integer vector multiply `_m`, `_x`, and `_z` forms, followed by lane multiply for floating, signed, and unsigned vector types.
- `svmulh` at lines 114293-116035: signed and unsigned high-half multiply for scalar `_n_*` and vector forms across 8/16/32/64-bit lanes, with `_m`, `_x`, and `_z` predicate variants.
- `svmullb` and `svmullt` at lines 116037-116939: SVE2 widening multiply of bottom or top halves, including scalar `_n_*`, vector, and lane-index forms. Lane forms carry `imm_index` constraints of `0..7` for 16-bit source lanes and `0..3` for 32-bit source lanes.
- `svmulx` at lines 116941-117593: floating-point multiply-extended forms for vector and scalar operands, across f16/f32/f64 and `_m`, `_x`, `_z` predicate policies.
- Logical and bit-select forms at lines 117595-118184 and 122040-124662: boolean `svnand`, `svnor`, and `svorn`; `svnbsl` for inverted bit select across signed and unsigned lane types; `svnot` for boolean and integer lane types; `svorr` for boolean, scalar, and vector OR forms.
- `svneg` at lines 118186-118842: floating and signed integer negation across f16/f32/f64 and signed integer widths, with `_m`, `_x`, and `_z` predicate policies.
- `svnmad`, `svnmla`, `svnmls`, and `svnmsb` at lines 118844-122038: negated floating fused multiply-add/subtract families, for vector and scalar `_n_*` operands over f16/f32/f64, again with `_m`, `_x`, `_z` variants.
- `svnmatch` at lines 119612-119734: SVE2 non-match comparisons for signed and unsigned 8/16-bit elements, returning `svbool_t`.
- `svorv` at lines 124664-124878: OR-across-vector reductions under a predicate, returning scalar signed or unsigned values by element width.
- Predicate operations at lines 124880-125624 and 126906-127214: `svpfalse`, `svpfirst`, `svpnext_b*`, `svpsel_lane_b*`, `svptest_any`, `svptest_first`, `svptest_last`, `svptrue_b*`, and `svptrue_pat_b*`.
- Polynomial multiply at lines 124924-125516: `svpmul`, `svpmullb`, `svpmullt`, and `_pair` variants, mostly SVE2 polynomial widening multiply data.
- Prefetch operations at lines 125626-126904: `svprfb`, `svprfd`, `svprfh`, and `svprfw` base, gather, offset/index, and `vnum` forms. These return `void` and encode `enum svprfop op` in the argument list.
- Saturating integer operations at lines 127216-129318: `svqabs` signed saturating absolute value, plus the start of signed and unsigned `svqadd` saturating add scalar and vector families. The trailing `svqadd[_u16]_m` record is incomplete in this chunk.

## Control Flow

There is no executable control flow in this JSON chunk. Runtime and test behavior is induced by consumers that parse this data:

1. CI invokes `crates/intrinsic-test` against `intrinsics_data/arm_intrinsics.json` for non-x86 targets.
2. The ARM JSON parser reads the full array and constructs `Intrinsic<ArmIntrinsicType>` records from parsed names, C signatures, architecture tags, and immediate constraints.
3. The parser strips bracket notation from names, maps return and argument types through `ArmIntrinsicType::from_c`, and converts immediate `minimum`/`maximum` metadata into inclusive `Constraint::Range(min..max + 1)`.
4. The generated intrinsic tests use those constraints to choose legal immediate values and validate signature compatibility.
5. `stdarch-verify` includes the same JSON and compares Rust-exposed ARM intrinsic signatures against the reference metadata. For most SVE intrinsics, runtime testing is delegated to the intrinsic-test tool rather than requiring per-function Rust tests.

The `instructions` arrays represent accepted lowering or assembly patterns rather than branches in this file. Multiple entries on one intrinsic usually mean several valid instruction sequences, especially destructive/tied forms and predicated forms that may require `MOVPRFX`.

## State And Semantics

The chunk is immutable reference data. The key state is the mapping from intrinsic name to type signature, predicate policy, register preparation, immediate range, architecture, and instruction sequence.

Predicate suffixes encode inactive-lane behavior and register tying:

- `_m` forms normally include an inactive or tied first vector operand such as `Zop1.*|Ztied1.*` or `Zinactive.*|Ztied.*`.
- `_x` forms use tied source/destination registers and leave inactive lanes architecturally unspecified or constrained by the instruction semantics.
- `_z` forms use untied source registers and commonly require `MOVPRFX` to zero inactive lanes before the operation.

Lane widths are tracked through register suffixes: `.B`, `.H`, `.S`, and `.D` correspond to 8, 16, 32, and 64-bit lanes. Predicate registers mirror element width with `Pg.B`, `Pg.H`, `Pg.S`, or `Pg.D`.

Scalar `_n_*` operands are represented as replicated vector registers using `[*]` in `Arguments_Preparation`, for example `Zop2.H[*]`. Some `_x` scalar saturating-add records permit tied scalar replication metadata such as `Zop2.H[*]|Ztied2.H[*]`.

Prefetch records are stateful only in the architectural sense: they return `void` and request memory prefetches. Their metadata maps base pointers to `Xbase`, gather bases/indices to vector registers, and derived indices such as `vnum * svcntb()` or `index * 8` to scalar address registers.

## Dependencies

Visible dependencies include Arm SVE/SVE2 C intrinsic type names such as `svbool_t`, `svint*_t`, `svuint*_t`, `svfloat*_t`, and `enum svprfop`. The Rust-side parser must also understand pointer declarations like `const void *base` and scalar integer arguments such as `uint64_t imm_index`.

The chunk depends on repository consumers outside the JSON file:

- `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/json_parser.rs` for JSON deserialization, name normalization, argument parsing, and immediate constraint conversion.
- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs` for signature verification against Rust ARM intrinsic declarations.
- `sources/rust/library/stdarch/ci/intrinsic-test.sh` for CI execution of the intrinsic-test binary with this JSON input.
- `sources/rust/library/stdarch/vendor.yml`, which lists `intrinsics_data/arm_intrinsics.json` as vendored data.

The semantic dependencies are Arm's official intrinsic catalog and instruction set definitions. Correctness requires each record's signature, ISA family, architecture tag, lane width, predicate behavior, immediate bounds, and instruction sequence to match the upstream Arm specification.

## Risks And Edge Cases

- The chunk ends inside `svqadd[_u16]_m`; a chunk-local JSON parser cannot parse the requested range as a complete array or even as a complete final object.
- The `instructions` field contains alternate sequences, not a single canonical lowering. Consumers that assume one sequence per intrinsic would lose valid `MOVPRFX` or destructive-form alternatives.
- Immediate ranges are closed in the JSON but converted to Rust range syntax with `max + 1`; off-by-one mistakes would generate invalid lane indices for `svmull*_lane`, `svpsel_lane_b*`, and pattern/immediate forms.
- Some `Arguments_Preparation` keys are expressions rather than literal argument names, such as `index * 8` and `vnum * svcntd()`. Parsers or validators that require exact argument-name keys would drop address-scaling metadata for prefetch forms.
- `_m`, `_x`, and `_z` suffixes share similar signatures but differ in tied registers and inactive-lane semantics. Collapsing them by base operation would be incorrect.
- SVE and SVE2 records are interleaved. A generator must preserve `SIMD_ISA` per record rather than assuming a family-wide ISA from neighboring records.
- The prefetch family uses `void` return type and `enum svprfop op`; these are unlike most vector-returning arithmetic records and may stress signature parsers or test generators.
- The chunk includes boolean predicate operations returning `svbool_t` or `bool`, scalar reductions returning primitive integers, and vector operations returning SVE vector types. Return-type handling must not assume one kind of result.

## Unresolved Cross-Chunk References

- The previous chunk is needed to see the records immediately before `svmul[_n_u8]_z`, including the rest of the scalar multiply family that begins before line 113095.
- The next chunk is needed to complete `svqadd[_u16]_m`, whose `Arguments_Preparation`, `Architectures`, and `instructions` fields continue after line 129318.
- The top and bottom of `arm_intrinsics.json` are outside this range, so this chunk alone cannot validate top-level JSON syntax, total record count, or whether commas around the boundary objects are correct.
- Type parsing, Rust declaration comparison, and test generation behavior are defined in other source files and are only inferred here from visible parser/test references, not from this JSON chunk itself.
- Upstream Arm source material that generated these records is not visible in this repository slice; exact spec conformance for each intrinsic remains a cross-source validation task.
