# Chunk Research: chunk_d8761ecf6911_0015

Source: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`  
Line range: 227204-243676

## Scope

This chunk is a generated/vendor-style JSON data segment for Arm NEON intrinsics in Rust's `stdarch` library. It is not Rust source code and defines no functions, methods, modules, or executable statements. The records are intrinsic metadata consumed by verification and intrinsic-test tooling.

The line range starts inside the tail of the previous `vfmlslq_laneq_low_f16` record, then contains 573 visible `"name"` entries from `vfmlslq_low_f16` through `vluti4q_lane_s16_x2`. It ends inside the `instructions` list for `vluti4q_lane_s16_x2`; the next record, `vluti4q_lane_s8`, begins after this chunk.

Major visible intrinsic groups:

- `vfmlslq_low_f16` and `vfms*`: fused multiply-subtract and widening multiply-subtract forms for half, single, and double precision, including scalar, vector, lane, `laneq`, `_n`, and `q` variants.
- `vget*`: high-half, low-half, scalar lane extraction, and `q` lane extraction for float, signed integer, unsigned integer, and polynomial vector types.
- `vhadd*` and `vhsub*`: signed and unsigned halving add/subtract across 8-, 16-, and 32-bit lane widths, both 64-bit and 128-bit vector forms.
- `vld1*` through `vld4*`: single-structure and multi-structure load families, including duplicate loads, ordinary loads, lane loads, `q` forms, and `_x2`/`_x3`/`_x4` structure-return forms.
- `vldap1*`: AArch64 LDAP1 lane loads for 64-bit float, polynomial, signed, and unsigned types in 1-lane and 2-lane vector forms.
- `vldrq_p128`: 128-bit polynomial scalar load metadata.
- `vluti2*` and the first `vluti4*` records: AArch64 table lookup intrinsics with lane and `laneq` selectors for 8- and 16-bit element families.

## APIs And Data Surface

Each complete record describes one public Arm intrinsic by a common schema:

- `SIMD_ISA`: all visible complete records use `"Neon"`.
- `name`: the intrinsic identifier, such as `vld1q_u8_x4` or `vfmsq_laneq_f32`.
- `arguments`: C/ACLE-style argument declarations, including vector types, scalar element types, pointer types, aggregate vector tuple types, and `const int` immediates.
- `return_type.value`: the declared return type. Load multi-structure records return tuple-like vector aggregate types such as `uint8x16x4_t`; lane-load records return the updated source vector type.
- `Arguments_Preparation`: operand constraints for verification, including register class/shape strings like `Vd.4S`, `Vn.8H`, `Vm.2D`, `Vt.16B`, scalar registers like `Sd`, `Dn`, and pointer register `Xn`.
- `Arguments_Preparation` immediate bounds: lane or index operands carry `minimum`/`maximum` ranges, for example `vget_lane_u8` uses 0-7, `vgetq_lane_u8` uses 0-15, 64-bit one-lane forms use 0-0, and `vluti2*_laneq_*` uses wider index ranges than `*_lane_*`.
- `Architectures`: architecture availability tags such as `v7`, `A32`, and `A64`.
- `instructions`: expected instruction mnemonics, including `FMLSL`, `FMLS`, `FMSUB`, `DUP`, `UMOV`, `SMOV`, `SHADD`, `UHADD`, `SHSUB`, `UHSUB`, `LD1`, `LD1R`, `LD2`, `LD2R`, `LD3`, `LD3R`, `LD4`, `LD4R`, `LDAP1`, `LDR`, `LUTI2`, and `LUTI4`.

The data is part of the `stdarch` verification surface. Nearby tooling includes `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs`, which includes this JSON and compares it against Rust-side intrinsic declarations, and `sources/rust/library/stdarch/ci/intrinsic-test.sh`, which passes `intrinsics_data/arm_intrinsics.json` to the `intrinsic-test` binary for non-x86 targets.

## Control Flow

There is no local runtime control flow in this JSON chunk. The effective control flow is in external consumers that parse the full JSON array:

- A JSON parser loads the complete file as a list of intrinsic records. This chunk alone is not parseable because the requested line range starts and ends inside records.
- Verification code maps each record by intrinsic name and compares names, signatures, return types, architecture availability, and expected instruction coverage against Rust declarations.
- Intrinsic-test generation can use `arguments`, immediate bounds, register preparation metadata, and expected instructions to construct compile-time or runtime tests.
- For lane and index forms, consumers must enforce the `minimum`/`maximum` constraints so generated tests and Rust APIs only use legal immediate values.
- For load families, consumers must account for pointer arguments and structure-return records; there is no executable pointer handling in the JSON itself.

Within the data, family ordering is mechanical: scalar/vector operation families appear before extract/halving arithmetic, then the load families progress from `vld1` to `vld4`, then acquire-style `vldap1`, polynomial 128-bit load, and lookup-table intrinsics.

## State Represented

The chunk represents declarative intrinsic state rather than mutable program state:

- Signature state: intrinsic names, argument arity, argument ordering, scalar/vector/pointer/aggregate types, and return types.
- Operand-mapping state: the intended Arm operand register shapes and register roles for each argument, including destination/source vector registers, pointer base register `Xn`, tuple components such as `vn.val[0]` and `vn.val[1]`, and lane/index immediates.
- Architecture state: whether each intrinsic is available on `v7`, `A32`, `A64`, or only a subset. Many newer FP64, LDAP1, LUTI2, and LUTI4 forms are A64-only; many 8/16/32-bit NEON forms include `v7`, `A32`, and `A64`.
- Instruction-selection state: the expected assembly mnemonic family for each intrinsic. Some high-level names map to different mnemonics by element width or form, for example `vget_lane_*` uses `SMOV` for signed extraction and `UMOV` for unsigned/polynomial extraction, while many high/low extractors use `DUP`.
- Immediate-range state: lane or index ranges vary by vector width, element size, and lane source width. These ranges are critical for Rust const-generic or immediate validation.

## Dependencies

This chunk depends on the full surrounding JSON file for structural validity. The first visible lines are the closing `instructions` array from the previous record, and the last line is inside the `instructions` array for `vluti4q_lane_s16_x2`.

External dependencies visible from repository references:

- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs` includes `../../../intrinsics_data/arm_intrinsics.json`, deserializes it with `serde_json`, and validates Rust intrinsic signatures against the metadata.
- `sources/rust/library/stdarch/ci/intrinsic-test.sh` passes this JSON to the `intrinsic-test` binary for Arm-related targets.
- `sources/rust/library/stdarch/vendor.yml` lists `intrinsics_data/arm_intrinsics.json`, indicating the file is treated as vendored/generated reference data.
- Correctness depends on the upstream Arm intrinsic documentation/data source and on the parser schema matching keys such as `SIMD_ISA`, `Arguments_Preparation`, `Architectures`, and `instructions`.
- The Rust-side intrinsic declarations, type parser, and skip lists in `stdarch-verify` must understand all types in this chunk, including polynomial types, tuple vector types, half-precision types, and new LUTI/LDAP instruction families.

## Risks

- The line range is not a valid standalone JSON fragment. Any chunk-local parser will fail unless it reconstructs the omitted prefix/suffix from adjacent chunks.
- The chunk starts after the `vfmlslq_laneq_low_f16` name and arguments; only its trailing `FMLSL` instruction closure is visible here. A merged report must recover that previous record from the prior chunk.
- The chunk ends at the `LUTI4` instruction mnemonic for `vluti4q_lane_s16_x2`; the closing brackets/braces are outside this range. Its completion and the next `vluti4q_lane_s8` record are cross-chunk references.
- Mechanical families are highly repetitive. A single wrong register shape, architecture tag, instruction mnemonic, lane bound, or tuple component name could pass casual review but break verification or generate invalid Arm tests.
- Several intrinsic names map to instruction mnemonics that are not one-to-one with the name prefix, especially `vld*_f64` forms using `LD1` in some places, duplicate forms using `LD*R`, and signed versus unsigned extraction using `SMOV` versus `UMOV`. These require exact consumer expectations.
- Immediate bounds are semantic API constraints. Incorrect `lane` or `index` ranges would affect Rust compile-time validation and could produce illegal instructions.
- Pointer-load records encode only pointer type and base register metadata; alignment, aliasing, memory safety, and volatile/acquire semantics are handled outside this JSON.
- Newer A64-only records such as `vldap1*`, `vluti2*`, and `vluti4*` depend on consumer support for their mnemonics and type patterns. Missing parser/test support would appear as verification failures rather than local JSON errors.

## Unresolved Cross-Chunk References

- Previous chunk: required to identify and fully describe the record that ends at lines 227204-227209. The visible context indicates it is `vfmlslq_laneq_low_f16`, with `FMLSL`, `A32`/`A64`, lane range 0-7, and arguments involving `float32x4_t r`, `float16x8_t a`, `float16x8_t b`, and `const int lane`.
- Next chunk: required to close `vluti4q_lane_s16_x2` after line 243676 and to continue the `vluti4q_lane_*` family. Immediate following context shows `vluti4q_lane_s8` and `vluti4q_lane_u16_x2` continue after this range.
- Per-file synthesis should compare this chunk's `vld1`-`vld4` families with adjacent chunks for preceding multiply/widening records and following LUTI4/LUTI table records so family counts and architecture-tag patterns are not split incorrectly.
