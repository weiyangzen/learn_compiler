# Chunk Research: chunk_cf7dfda34488_0006

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`  
Line range: 80669-96916

## Scope and Boundaries

This chunk is a contiguous slice of the ARM intrinsic metadata JSON. It starts in the closing lines of a preceding `svldnt1sw_gather_[u64]index_u64` object and ends before the closing lines of a following `svmin[_u32]_z` object. Within the requested range, there are 453 complete top-level intrinsic records from lines 80671-96889, plus two partial boundary records:

- Prior chunk owns the start of `svldnt1sw_gather_[u64]index_u64`, whose final lines are visible at 80669-80670.
- Next chunk owns the end of `svmin[_u32]_z`, which begins at 96890 and continues past 96916.

All complete records in this chunk target `Architectures: ["A64"]`. The complete records are split between `SIMD_ISA: "SVE2"` for the non-temporal gather-load block and `SIMD_ISA: "SVE"` for the arithmetic, compare, length, and reduction blocks.

## APIs and Data Shape

The chunk is declarative metadata, not executable Rust. Each complete object follows the file's standard intrinsic schema:

- `SIMD_ISA`: feature family selector, here `SVE2` or `SVE`.
- `name`: Arm C intrinsic spelling with bracketed optional name fragments such as `svmax[_u32]_m` or `svldnt1uh_gather_[s64]offset_s64`.
- `arguments`: ordered C-like argument declarations.
- `return_type.value`: C-like return type.
- `Arguments_Preparation`: map from argument names or computed expressions to expected assembly operand registers.
- `Architectures`: always `["A64"]` here.
- `instructions`: one or more acceptable instruction sequences.

The main complete API families are:

- Lines 80671-82242: SVE2 non-temporal gather loads: `svldnt1sw`, `svldnt1ub`, `svldnt1uh`, and `svldnt1uw`, using `LDNT1SW`, `LDNT1B`, `LDNT1H`, and `LDNT1W`.
- Lines 82243-82451: `svlen` vector-length count intrinsics, using `CNTB`, `CNTH`, `CNTW`, and `CNTD`.
- Lines 82452-82733: `svlogb` floating-point exponent extraction, using `FLOGB`.
- Lines 82734-87293: `svlsl`, `svlsl_wide`, `svlsr`, and `svlsr_wide`, using logical shift instructions `LSL`, `LSLR`, `LSR`, and `LSRR`.
- Lines 87294-90109: `svmad`, using `MAD` for integer forms and `FMAD` for floating-point forms.
- Lines 90110-90233: `svmatch`, returning predicates from `MATCH`.
- Lines 90234-94703: max-family intrinsics: `svmax`, `svmaxnm`, `svmaxnmp`, `svmaxnmv`, `svmaxp`, and `svmaxv`, using signed, unsigned, and floating max instructions.
- Lines 94704-96889: beginning of min-family intrinsics, from `svmin[_f16]_m` through `svmin[_u32]_x`, using `FMIN`, `SMIN`, and `UMIN`. The corresponding `svmin[_u32]_z` record is only partially visible at the end of the requested range.

## Control Flow Semantics

Consumers traverse this section as a JSON array of independent intrinsic descriptors. There is no local branching code, but the metadata encodes control-flow-like alternatives through name suffixes, predicate modes, and instruction alternatives.

Predicate suffixes are central:

- `_m` records preserve inactive lanes through tied inactive/source operands. Their `Arguments_Preparation` often contains tied alternatives such as `Zop1.H|Ztied1.H`.
- `_x` records model don't-care inactive lanes. They frequently list both direct instruction forms and `MOVPRFX`-prefixed forms.
- `_z` records model zeroing inactive lanes and generally require `MOVPRFX` before the arithmetic instruction.

Instruction alternatives are expressed as arrays under `instructions`. For example, many arithmetic records allow both a single instruction sequence and a `MOVPRFX` plus operation sequence. The verification layer must treat these alternatives as acceptable generated assembly patterns, not as multiple instructions that must all appear.

The gather-load records encode address calculation paths through argument names and preparation keys. Some records use base-vector forms such as `svuint32_t bases` or `svuint64_t bases`; others use scalar pointer base plus vector indices or offsets. Index forms may encode scaling in preparation keys, for example expressions like `indices * 4` in the adjacent visible boundary object, while offset forms pass the offset vector directly.

## State and Dependencies

The state represented here is type and operand-binding metadata:

- Predicate granularity is encoded by registers such as `Pg.B`, `Pg.H`, `Pg.S`, and `Pg.D`.
- Vector element width is encoded by register lanes such as `.B`, `.H`, `.S`, and `.D`.
- Tied operands use pipe-separated alternatives like `Zop1.S|Ztied1.S`, which indicate destructive or tied-register assembly forms.
- Scalar immediate or scalar element operands are represented with lane forms such as `Zop2.H[*]`, `Zop2.S[*]`, and `Zop2.D[*]`.
- Gather-load address operands use `Xbase`, `Xoffset`, `Zbases.S`, `Zbases.D`, `Zoffsets.S`, and `Zoffsets.D`.

Known local consumers include:

- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs`, which includes the full `arm_intrinsics.json` and uses it for signature verification against generated Rust intrinsic metadata.
- `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/json_parser.rs`, whose parser defines the accepted JSON field shape with `serde(deny_unknown_fields)`. That path filters for Neon when constructing runtime tests, but schema validity still matters for any consumer parsing the full file.

## Risks

The largest risk in this chunk is schema or spelling drift in a generated data file. Field names are case-sensitive, and `Arguments_Preparation` keys must line up with argument names or known computed expressions. A typo in a key such as `offsets`, `indices * 4`, or a tied register spelling may not look syntactically wrong in JSON but can break downstream verification or test generation.

The bracketed intrinsic-name fragments are also sensitive. Consumers commonly normalize names by removing `[` and `]`; inconsistent placement can cause Rust intrinsic names to mismatch Arm documentation entries or generated symbol names.

The instruction alternatives need careful interpretation. `MOVPRFX`-prefixed entries are alternative legal encodings for many predicated SVE operations. Treating the `instructions` list as an ordered mandatory list rather than alternatives would over-constrain verification.

Boundary risk is present because this requested line range does not align with full JSON object boundaries. Any merged report or automated extractor should avoid double-counting the partial `svldnt1sw_gather_[u64]index_u64` object at the start and the partial `svmin[_u32]_z` object at the end.

## Unresolved Cross-Chunk References

- The previous chunk contains the beginning and most of `svldnt1sw_gather_[u64]index_u64`; only its final instruction/closing lines are visible here.
- The next chunk contains the rest of `svmin[_u32]_z` and likely continues the remaining `svmin` widths and suffix modes after `svmin[_u32]_x`.
- The full min-family symmetry cannot be verified from this chunk alone because `svmin[_u64]`, remaining unsigned forms, and any trailing reductions are outside this line range.
- Register and instruction conventions should be reconciled with neighboring chunks containing the preceding load family entries and following min-family entries to detect omissions or asymmetric variants.
