# Chunk Research: chunk_c75aedaaad14_0022

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 53451-55994

## Scope

This chunk is a contiguous data slice inside the `constexpr uint64_t POW10_SPLIT_2[][5]` table. It contains 2,544 initializer rows and no declarations beyond the already-open table. Counting from the first data row of `POW10_SPLIT_2`, this range covers table elements approximately `POW10_SPLIT_2[17490]` through `POW10_SPLIT_2[20033]`.

The table belongs to LLVM libc's long-double float-to-decimal support. Each row has five unsigned 64-bit limbs, representing a precomputed multi-limb integer used by Ryu-style decimal digit extraction for negative binary exponents when table mode is enabled. This chunk starts and ends in the middle of the table, so it is not syntactically standalone.

## APIs And Data Defined

- No functions, classes, templates, macros, namespaces, include guards, or new symbols are introduced in this line range.
- The only API surface visible here is the continued population of `POW10_SPLIT_2`, declared earlier as `constexpr uint64_t POW10_SPLIT_2[][5]`.
- Every visible row has the shape `{limb0, limb1, limb2, limb3, limb4}` with `u`-suffixed integer literals.
- Many rows have leading zero limbs in bursts, for example `{0u, ...}`, `{0u, 0u, ...}`, or `{0u, 0u, 0u, ...}`. These are data-dependent sparse high/low limb patterns, not control markers.
- The fifth limb is often much smaller than 64 bits in this table slice. That is consistent with the table storing a bounded 320-bit intermediate value using five `uint64_t` limbs.

## Control Flow

There is no direct control flow in this chunk. It is compile-time constant data.

The consuming control path is in `sources/llvm-project/libc/src/__support/float_to_string.h` under the table-mode branch for negative exponent conversion:

1. The caller has a binary floating-point exponent and a requested decimal block index after the decimal point.
2. `idx` is derived from `-exponent / IDX_SIZE`, where the long-double constants use `IDX_SIZE = 128`.
3. If `block_index < MIN_BLOCK_2[idx]`, the requested block is known to be zero and lookup is skipped.
4. Otherwise `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]` selects an entry in `POW10_SPLIT_2`.
5. If `p >= POW10_OFFSET_2[idx + 1]`, later digits are known zero and lookup is skipped.
6. Otherwise `val = POW10_SPLIT_2[p]` loads one five-limb table row, and the conversion path uses it with `mul_shift_mod_1e9` to compute a base-1e9 decimal block.

This chunk therefore affects runtime behavior only through the numeric contents at selected `p` indices.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes by itself.
- The rows become static compile-time data in translation units that include `float_to_string.h` through `ryu_long_double_constants.h`.
- Runtime state affected by consumers is decimal output generation for long-double values, especially blocks after the decimal point for negative binary exponents.
- Correctness depends on positional indexing. The row values are meaningful only at their exact offsets relative to `POW10_OFFSET_2` and `MIN_BLOCK_2`; inserting, deleting, reordering, or editing a row changes which precomputed power is returned for later conversions.
- The table is used as an immutable lookup cache. It trades binary size and compile-time constant storage for avoiding dynamic large-integer power calculations in the default table mode.

## Dependencies

- `hdr/stdint_proxy.h` supplies the fixed-width integer aliases used by the header, including `uint64_t`.
- `<stddef.h>` supplies `size_t` for table-related constants declared earlier in the file.
- Earlier declarations in this same header define `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`; those constants define how consumers map exponent/block pairs into this table.
- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header for long-double-specialized formatting when long double is not treated as plain float64 or double-double and specialization is not disabled.
- `float_to_string.h` also has fallback calculation modes controlled by `LIBC_COPT_FLOAT_TO_STR_NO_TABLE`, `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, and `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`; this chunk is relevant when the table branch is compiled.
- The loaded row is consumed as a `UInt<MID_INT_SIZE>`-compatible multi-limb value and passed into internal arithmetic helpers such as `mul_shift_mod_1e9`.

## Risks And Invariants

- The primary invariant is exact generated-data fidelity. A single changed literal can produce incorrect decimal digits for a narrow long-double exponent/block combination without causing a compile error.
- Row count and row order are part of the contract. `POW10_OFFSET_2` stores absolute offsets into `POW10_SPLIT_2`, so chunk-local insertion or deletion shifts every subsequent lookup.
- The five-limb width must remain stable. Consumers expect each row to fit the declared `[5]` element type and the long-double `MID_INT_SIZE = 320` arithmetic path.
- The `u` suffixes and `uint64_t` declaration are important for unsigned constant typing. Values exceed signed 64-bit range in many rows.
- The table is very large, so manual edits are hard to review. Regeneration or checksum-style comparison against the authoritative generator is safer than hand-modifying individual rows.
- Boundary-only review cannot prove the table is complete because this chunk starts after the table declaration and ends before the closing brace.
- Tests that cover ordinary decimal formatting may not hit this exact `p` range. High-magnitude or very small long-double values may be needed to exercise rows in this chunk.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT_2` is earlier at line 35960, outside this chunk.
- The closing rows and terminating `};` for `POW10_SPLIT_2` are far later at line 120476, outside this chunk.
- The offset arrays `POW10_OFFSET_2` and `MIN_BLOCK_2` are near the top of the file and are required to map this chunk's rows to exponent/block ranges.
- Adjacent chunks contain immediately preceding and following rows. They are required to validate continuity, total row count, and the absence of shifted indices at lines 53450/53451 and 55994/55995.
- The generator or upstream source used to produce these constants is not visible in this chunk, so the mathematical derivation of each literal remains external.
