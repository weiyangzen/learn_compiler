# Chunk Research: chunk_8df37834e2c8_0005

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 65038-80668

## Scope

This chunk covers a large middle section of the ARM intrinsic metadata JSON used by Rust `stdarch`. The visible data is entirely declarative: a sequence of SVE and SVE2 intrinsic records for predicated loads, gathers, structure loads, first-faulting loads, non-faulting loads, and non-temporal loads. There is no executable code in this range, but the records define API signatures and instruction/register mappings consumed by verification and intrinsic-test tooling.

The range starts inside the tail of a preceding `LD1H` record at lines 65038-65048, then contains complete records from `svld1uh_gather_[s64]index_u64` onward. It ends inside the `svldnt1sw_gather_[u64]index_u64` record at line 80668, just before that object is closed on the following lines.

## APIs and Data Records

- The chunk contributes named intrinsic metadata records. Each record has a common schema: `SIMD_ISA`, `name`, `arguments`, `return_type.value`, `Arguments_Preparation`, `Architectures`, and `instructions`.
- All visible records target `Architectures: ["A64"]`.
- The visible ISA split is mostly SVE, with an SVE2 tail for non-temporal gather and extending-load forms. The chunk contains 423 visible `SIMD_ISA: "SVE"` entries and 81 visible `SIMD_ISA: "SVE2"` entries; this count includes the partial final record whose opening fields are inside the range.
- The chunk exposes API names for these families:
  - `svld1uh_*` and `svld1uw_*`: unsigned halfword/word loads that widen into 32-bit or 64-bit integer vector results.
  - `svld2*`, `svld3*`, and `svld4*`: structure loads returning tuple vector types such as `svint32x2_t`, `svuint8x3_t`, and `svfloat64x4_t`.
  - `svldff1*`: first-faulting scalar, gather, sign-extending, zero-extending, and `vnum` load variants.
  - `svldnf1*`: non-faulting scalar and `vnum` load variants, including extending byte/halfword/word forms.
  - `svldnt1*`: non-temporal scalar, gather, and `vnum` load variants.
  - `svldnt1sb*`, `svldnt1sh*`, and `svldnt1sw*`: SVE2 non-temporal sign-extending gather loads. The final `svldnt1sw_gather_[u64]index_u64` record is only partially inside this chunk.
- Return types are ARM SVE C intrinsic types, for example `svfloat16_t`, `svint64_t`, `svuint32_t`, and tuple types like `svfloat32x3_t`. The JSON is a source of truth for matching Rust intrinsic wrappers/tests against the ARM reference signatures.

## Control Flow

- This file has no local branches or functions. Runtime or test behavior is data driven by downstream parsers.
- Consumers parse the top-level JSON array into intrinsic records, then match by `name` against Rust-side declarations or generated tests.
- The implied control flow for each record is:
  1. Load the intrinsic by `name`.
  2. Validate or generate a function signature from `arguments` and `return_type.value`.
  3. Map source arguments and derived address expressions through `Arguments_Preparation`.
  4. Associate the intrinsic with one or more expected instruction mnemonics from `instructions`.
- Some records list the same instruction mnemonic twice in nested instruction arrays, especially contiguous and `vnum` structure load forms. This likely preserves generator/test expectations about accepted instruction spellings or variants, so duplicate-looking instruction lists should not be collapsed without checking the parser contract.

## State and Addressing Semantics

- The chunk is immutable metadata. It does not mutate repository or runtime state by itself.
- Predicate arguments are consistently represented as `svbool_t pg` and prepared into predicate registers whose lane suffix matches the element width: `Pg.B`, `Pg.H`, `Pg.S`, or `Pg.D`.
- Contiguous loads generally prepare `base` as `Xbase`; `vnum` forms add derived index expressions such as `vnum * svcntb()`, `vnum * svcnth()`, `vnum * svcntw()`, or `vnum * svcntd()` mapped to `Xindex`.
- Gather forms use several addressing shapes:
  - Scalar base plus vector indices or offsets, mapping `indices` to `Zindices.S`/`Zindices.D` or `offsets` to `Zoffsets.S`/`Zoffsets.D`.
  - Vector base forms such as `gather[_u32base]` and `gather[_u64base]`, mapping base vectors to `Zbases.S` or `Zbases.D`, sometimes with scalar `Xoffset`.
  - Scaled-index expressions such as `indices * 2`, `indices * 4`, or `indices * 8` mapped to `Zoffsets.D` for sign/zero-extending gather loads where the instruction takes byte offsets.
- `instructions` in this range are all load mnemonics. Visible mnemonics include `LD1H`, `LD1W`, `LD2B/H/W/D`, `LD3B/H/W/D`, `LD4B/H/W/D`, `LDFF1B/H/W/D`, `LDFF1SB/SH/SW`, `LDNF1B/H/W/D`, `LDNF1SB/SH/SW`, and `LDNT1B/H/W/D`, `LDNT1SB/SH/SW`.

## Dependencies

- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs` includes this JSON with `include_bytes!("../../../intrinsics_data/arm_intrinsics.json")`, deserializes it with `serde_json`, and verifies Rust-side signatures against parsed intrinsic metadata.
- `sources/rust/library/stdarch/ci/intrinsic-test.sh` passes `intrinsics_data/arm_intrinsics.json` to the `intrinsic-test` binary for non-x86 targets.
- `sources/rust/library/stdarch/vendor.yml` lists `intrinsics_data/arm_intrinsics.json`, so the file is tracked as vendored/reference data.
- Schema dependencies visible in the chunk include stable field names (`SIMD_ISA`, `Arguments_Preparation`, `Architectures`, `instructions`) and exact ARM ACLE type spellings. Tooling that consumes this file likely assumes these strings remain exact.
- Architectural dependencies are ARM A64 SVE/SVE2 instruction availability and ACLE naming conventions for SVE load intrinsics.

## Risks and Maintenance Notes

- The chunk boundaries split JSON objects. A per-file merge must account for the previous chunk's record ending at lines 65038-65048 and the next chunk's closing lines for `svldnt1sw_gather_[u64]index_u64`.
- The `name` strings encode overload/addressing semantics with bracket syntax such as `[_u64base]`, `[s64]index`, and `[_f64]`. Small spelling changes can break lookups in verification tooling even when the record remains valid JSON.
- `Arguments_Preparation` keys are not always raw argument names; they can be expressions such as `indices * 4` or `vnum * svcntd()`. Consumers must treat these as structured generator metadata or exact strings, not as a simple argument-name map.
- Lane suffixes on registers (`.B`, `.H`, `.S`, `.D`) must agree with return type, predicate granularity, and instruction mnemonic. A typo can still produce valid JSON but invalid generated tests or wrong expected assembly.
- SVE and SVE2 records are interleaved by load family rather than separated into files. Feature gating or test selection must derive availability from `SIMD_ISA`, not from file position.
- Duplicate-looking instruction entries may be intentional. Deduplication, sorting, or schema-normalization scripts could change downstream expectations.
- This range is dominated by memory-access intrinsics, which are singled out in `stdarch-verify/tests/arm.rs` for generated runtime-test coverage. Changes here can affect both signature verification and generated load/store tests.

## Unresolved Cross-Chunk References

- The full intrinsic record immediately before `svld1uh_gather_[s64]index_u64` starts in the prior chunk and is only represented here by its closing `Arguments_Preparation`, `Architectures`, and `instructions` fields.
- The `svldnt1sw_gather_[u64]index_u64` record is not closed within this range; the next chunk contains its final closing brackets and subsequent `svldnt1sw` variants.
- The complete top-level JSON array opening, earlier NEON/SVE records, and later load/store families are outside this chunk.
- Exact parser behavior for fields such as `Arguments_Preparation` and duplicate instruction alternatives is defined outside this file in `stdarch-verify` and `intrinsic-test` code.
- The merged file report should reconcile this chunk with adjacent chunks to describe whole-file ordering, full schema invariants, and all ARM intrinsic families represented in `arm_intrinsics.json`.
