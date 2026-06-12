# Chunk Research: chunk_812cbbda2573_0026

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 63581-66101

## Scope

This chunk is a middle slice of the generated-style LLVM libc long-double Ryu constants header. The requested range lies entirely inside the `constexpr uint64_t POW10_SPLIT_2[][5]` initializer, which starts at line 35960 and continues beyond line 66101.

The chunk contains only table initializer rows. There are no function bodies, classes, templates, macros, branches, loops, comments, namespace changes, or declaration boundaries in this range. Each visible line is one five-limb `uint64_t` entry for the negative-power long-double lookup table used by table-mode floating-point-to-decimal conversion.

## APIs And Data Defined

- This chunk does not introduce a new API symbol. It contributes rows to the already-open global header constant `POW10_SPLIT_2`.
- `POW10_SPLIT_2` has element type `uint64_t[5]`. The five limbs match the file-level `MID_INT_SIZE = 320`, so each row encodes a 320-bit precomputed integer fragment.
- The chunk begins at table row text `{16965796776239300463u, 10810692635572727366u, 12662056540092936991u, 17313433327290679458u, 993534u}` on line 63581.
- The chunk ends at table row text `{15681379800086351767u, 7120682302565980725u, 6495280748959328576u, 236336535888598094u, 1075681u}` on line 66101.
- All entries use unsigned integer literals with `u` suffixes. Several first-four limb values exceed 32-bit range, so the surrounding `uint64_t` element type is required for correct representation.
- The fifth limb is typically much smaller than the first four limbs in this slice, consistent with the high limb of a bounded 320-bit value.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is controlled by consumers that index into the completed table.

The relevant consumer path is in `sources/llvm-project/libc/src/__support/float_to_string.h`:

- In table mode, `get_negative_block()` computes `idx = -exponent / IDX_SIZE`, rejects blocks below `MIN_BLOCK_2[idx]`, computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`, checks `p` against `POW10_OFFSET_2[idx + 1]`, then reads `POW10_SPLIT_2[p]`.
- The selected five-limb table row is used with `TABLE_SHIFT_CONST` to compute decimal block digits through `internal::mul_shift_mod_1e9()`.
- `is_lowest_block()` uses the same offset/min-block relationship to decide whether lower fractional decimal blocks are guaranteed zero.
- `zero_blocks_after_point()` can use `MIN_BLOCK_2[-exponent / IDX_SIZE]` for long-double formatting when the mega long-double table configuration is enabled.

This chunk therefore affects negative-exponent, after-the-decimal-point digit generation for long double conversions, but only through data lookup.

## State And Ownership

- The visible data is immutable `constexpr` table content with static storage duration as part of the included header.
- The chunk owns no mutable state, performs no writes, and has no initialization side effects.
- Ordering is part of the data contract. The entries are meaningful only at their exact positions in the full `POW10_SPLIT_2` array because consumers derive indices through `POW10_OFFSET_2` and `MIN_BLOCK_2`.
- The range is not independently syntactically valid C++; it relies on earlier chunks for the declaration and later chunks for continuation and closure.

## Dependencies

- Direct declaration dependencies are outside this chunk:
  - `uint64_t` is provided by `hdr/stdint_proxy.h`.
  - `MID_INT_SIZE`, `TABLE_SHIFT_CONST`, `IDX_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2` are declared near the top of the same header.
- Main consumer dependency:
  - `float_to_string.h` includes `ryu_long_double_constants.h` and reads `POW10_SPLIT_2` under the long-double table path.
- Generation dependency:
  - `sources/llvm-project/libc/utils/mathtools/ryu_tablegen.py` contains generator logic that prints `POW10_SPLIT_2[][MID_INT_SIZE / 64]`, plus matching `POW10_OFFSET_2` and `MIN_BLOCK_2` arrays. This chunk appears to be generated output from that table layout.
- Build dependency:
  - `sources/llvm-project/libc/src/__support/CMakeLists.txt` lists `ryu_long_double_constants.h` as a support header.

## Risks And Invariants

- Numeric fidelity is the primary risk. A single wrong limb in this chunk can compile cleanly but produce incorrect decimal digits for specific long double values and exponents.
- Positional integrity is critical. Inserting, removing, or reordering any row would shift all later `p` indices and break the relationship with `POW10_OFFSET_2`.
- The five-limb width must remain synchronized with `MID_INT_SIZE = 320` and consumer integer operations. Changing the table shape without changing consumers would be an ABI/API-level header break.
- Boundary edits are risky because the chunk starts and ends in the middle of the initializer. Missing commas or malformed rows in adjacent chunks would affect this chunk's syntactic validity.
- Manual review cannot validate the mathematical correctness of the constants locally; verification requires regenerating the table or testing conversions that exercise these exact indices.
- Because this is a large header-resident table, compile-time and binary-size impact depends on whether the mega long-double table mode includes and ODR-uses these constants.

## Unresolved Cross-Chunk References

- The opening declaration for `POW10_SPLIT_2` is at line 35960, outside this chunk.
- Lines 1-58 define the include guard, type includes, sizing constants, and offset/min-block arrays that explain how consumers address this table.
- Lines 66102 and later continue the same `POW10_SPLIT_2` initializer. The array closure and final include-guard closure are far outside this chunk.
- The exact exponent bucket and decimal block range represented by these rows cannot be determined from this chunk alone; it requires counting the row offset from the start of `POW10_SPLIT_2` and mapping through `POW10_OFFSET_2` and `MIN_BLOCK_2`.
- Runtime rounding behavior and formatting decisions are implemented in `float_to_string.h` and downstream printf/stdlib conversion code, not in this constants slice.
