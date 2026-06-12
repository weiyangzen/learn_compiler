# Chunk Research: chunk_3b28e04a7717_0004

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 48901-65037

## Scope And Shape

This chunk is a contiguous slice of the large ARM intrinsic metadata JSON array. It starts at the tail of a previous `sveortb` object, with only that object's `Architectures` and `instructions` fields visible at lines 48901-48910, then continues through 508 visible `name` entries. It ends inside the `svld1uh_gather_[s64]index_s64` object at lines 65018-65037, before that object's architecture and instruction fields. The first fully visible object is `sveortb[_n_s8]` at lines 48912-48942, and the last fully closed object visible in this chunk is `svld1uh_gather_[s32]offset_u32` at lines 64987-65017.

The data is declarative rather than executable: each object describes one Rust/ACLE-style ARM SVE or SVE2 intrinsic variant by intrinsic name, argument list, return type, register allocation hints, architecture availability, and one or more candidate instruction sequences. All visible entries target `A64`.

Within this range, the visible ISA split is 163 `SVE2` entries and 345 `SVE` entries. The range is dominated by SVE/SVE2 families from `sveortb` through early `svld1uh_gather` records:

- SVE2 bitwise/reduction and arithmetic families: `sveortb`, `svhadd`, `svhsub`, `svhsubr`, `svhistcnt`, and `svhistseg`.
- SVE scalar/vector element manipulation and extraction families: `sveorv`, `svexpa`, `svext`, `svextb`, `svexth`, `svextw`, `svget2`, `svget3`, `svget4`, `svindex`, `svinsr`, `svlasta`, and `svlastb`.
- SVE load families: contiguous `svld1`, gather `svld1_gather`, vector-numbered `svld1_vnum`, read-only/replicating `svld1ro` and `svld1rq`, sign-extending `svld1sb`, `svld1sh`, `svld1sw`, zero-extending `svld1ub`, and early `svld1uh` gather variants.

## APIs And Data Contract

Each complete intrinsic record follows a stable schema:

- `SIMD_ISA`: either `SVE` or `SVE2`.
- `name`: intrinsic spelling, often with bracketed template markers such as `svhadd[_n_s16]_m`, `svld1_gather_[s32]offset[_u32]`, or concrete overload-like names such as `svindex_s16`.
- `arguments`: ordered C/ACLE type strings, including vector types (`svint32_t`, `svuint64_t`, `svfloat16_t`), predicate masks (`svbool_t pg`), scalar immediates (`uint64_t imm_index`), and pointers (`const uint16_t *base`).
- `return_type`: usually a `value` entry with either an SVE vector type or scalar lane type.
- `Arguments_Preparation`: per-argument register binding metadata for most instruction-backed records. Tuple extractors such as `svget2`, `svget3`, and `svget4` visibly omit instruction and argument-preparation metadata in this slice, implying generation logic must have a special path for tuple accessors.
- `Architectures`: always includes `A64` in visible entries.
- `instructions`: instruction alternatives, often a single opcode row and sometimes multiple rows to model tied operands or required `MOVPRFX` sequences.

Representative examples:

- `sveortb[_n_s8]` maps an even vector, vector operand, and scalar-lane replicated operand to `EORTB` or `MOVPRFX; EORTB`, with register forms `Zeven.B|Ztied.B`, `Zop1.B`, and `Zop2.B[*]`.
- `svexpa[_f16]` maps an unsigned integer vector operand to a floating vector return via `FEXPA`, using `Zop.H`.
- `svhadd[_n_s16]_m`, `_x`, and `_z` share the same public argument/return types but differ in tied register and `MOVPRFX` preparation, which encodes the semantic distinction between merge, don't-care, and zeroing predicate forms.
- `svlasta[_u16]` and `svlastb[_f16]` reduce a vector under a predicate into a scalar result using `LASTA` or `LASTB`.
- `svld1uh_gather_[s32]offset_u32` describes a predicated gather load from `const uint16_t *base` with signed 32-bit vector offsets, returning `svuint32_t` and lowering to `LD1H`.

## Control Flow And Generation Semantics

There is no in-file imperative control flow. The effective control flow is imposed by downstream consumers that iterate the JSON array and interpret each object.

The chunk's ordering is meaningful for family grouping. It starts in the `sveortb` SVE2 family, progresses through simple SVE operations, then large SVE2 half-add/subtract families, then SVE indexing/extraction/load families. A generator can process records linearly, but must treat bracketed `name` fragments as part of the intrinsic naming contract, not as JSON syntax.

Instruction alternatives encode lowering decisions:

- Many SVE2 arithmetic records list both direct operation and `MOVPRFX`-prefixed forms. The `svhadd[_n_s16]_m` record has `SHADD` and `MOVPRFX, SHADD` alternatives, while `_x` variants can include two direct `SHADD` alternatives plus one prefixed alternative because either operand may be tied.
- `_z` variants commonly require `MOVPRFX` before the arithmetic instruction, reflecting zeroing preparation before the predicated operation.
- Non-mutating SVE records such as `FEXPA`, `INDEX`, `INSR`, `LASTA`, `LASTB`, and many load records usually contain one direct instruction row or repeated direct rows.
- Gather load families encode addressing mode through argument names and register classes: `base` may be vector base registers (`Zbases.S`/`Zbases.D`) or scalar pointer registers (`Xbase`), and index/offset vectors use `Zindices.*` or `Zoffsets.*`.

## State And Register Metadata

Persistent state is not mutated by this JSON file. The key state-like content is the register/operand contract in `Arguments_Preparation`.

Important register metadata patterns visible in this chunk:

- Predicate masks use element-width-specific predicate registers such as `Pg.B`, `Pg.H`, `Pg.S`, and `Pg.D`.
- Vector operands use width-specific `Z` registers such as `Zop.B`, `Zop.H`, `Zop.S`, and `Zop.D`.
- Tied operands are encoded with pipe alternatives such as `Zop1.H|Ztied1.H`, `Zop2.H[*]|Ztied2.H[*]`, and `Zeven.B|Ztied.B`.
- Scalar duplicated/vector-immediate forms use `[*]` suffixes, for example `Zop2.H[*]` for `_n_` SVE2 arithmetic forms.
- Scalar base pointer loads use `Xbase`; vector base gathers use `Zbases.S` or `Zbases.D`.
- Tuple getter records (`svget2`, `svget3`, `svget4`) expose tuple argument and immediate index types but no visible instruction list. Downstream consumers need to supply or recognize a non-instruction lowering path for these.

The most frequent instruction families in this chunk are `MOVPRFX`-assisted SVE2 operations, half-add/subtract opcodes (`SHADD`, `UHADD`, `SHSUB`, `UHSUB`, `SHSUBR`, `UHSUBR`), SVE loads (`LD1B`, `LD1H`, `LD1W`, `LD1D`, `LD1SB`, `LD1SH`, `LD1SW`, read-only and replicate forms), and lane/element operations (`EXT`, `LASTA`, `LASTB`, `INSR`, `INDEX`).

## Dependencies And Consumers

Visible dependencies are schema-level and toolchain-level rather than Rust module imports:

- The JSON depends on the surrounding `arm_intrinsics.json` array for syntactic validity. This chunk alone is not valid standalone JSON because it begins and ends inside objects.
- It depends on consumers understanding Arm SVE/SVE2 ACLE type names and instruction mnemonics.
- It depends on code generation or validation logic elsewhere in `stdarch` to interpret `SIMD_ISA`, `Arguments_Preparation`, `Architectures`, and `instructions` consistently.
- It depends on downstream register-class parsing for compact metadata strings such as `Zop2.S[*]|Ztied2.S[*]`.
- It depends on target feature gating for `SVE` versus `SVE2`; all records visible here are `A64`, but SVE2 records require stricter feature gating than SVE records.

## Risks

- Boundary risk: lines 48901-48910 are the tail of a previous object and lines 65018-65037 are the start of an object that continues beyond the chunk. Any merge step must combine adjacent chunks before validating object completeness.
- Schema optionality risk: some visible records, notably `svget2`, `svget3`, and `svget4`, lack `Arguments_Preparation` and `instructions`. Consumers that assume instruction-backed metadata for every record may fail or generate incomplete bindings.
- Near-duplicate drift risk: the chunk has hundreds of family variants whose only differences are lane width, signedness, predicate suffix (`_m`, `_x`, `_z`), scalar versus vector operand, and register class. A single inconsistent register suffix, return type, or instruction row can affect only one overload and be hard to notice.
- Tied-register risk: `MOVPRFX` alternatives and `Ztied*` operands encode important destructive/in-place constraints. Mishandling these strings can produce incorrect instruction selection for predicated SVE2 arithmetic.
- Feature-gating risk: `SVE2` records are interleaved with `SVE` records. A generator that keys only on architecture `A64` would expose SVE2 intrinsics under insufficient target features.
- Memory-addressing risk: gather load names distinguish vector base, scalar base with index, and scalar base with offset forms. The metadata uses different argument names and register classes (`bases`, `base`, `indices`, `offsets`); consumers must not normalize these away.
- Type-extension risk: sign-extending and zero-extending load families (`svld1sb`, `svld1sh`, `svld1sw`, `svld1ub`, `svld1uh`) return wider signed or unsigned vectors while loading narrower memory element types. This is easy to mis-model if pointer element type is used as the return width.

## Unresolved Cross-Chunk References

- The `sveortb` object whose instruction list ends at lines 48901-48910 begins before this chunk. Its `name`, arguments, and return type must be read from the previous chunk to validate the complete record.
- The `svld1uh_gather_[s64]index_s64` object begins at lines 65018-65037 but continues into the next chunk. Its `Architectures`, `instructions`, and closing delimiter are unresolved here.
- The broader `svld1uh` family continues after this chunk, so signed/unsigned index and offset coverage cannot be assessed from this range alone.
- Earlier `sveortb` variants and later load variants outside the range are needed to verify whether every signedness/width/addressing combination is present.
- This report does not determine downstream Rust API names, cfg attributes, or generated test coverage; those consumers are outside the requested source range.
