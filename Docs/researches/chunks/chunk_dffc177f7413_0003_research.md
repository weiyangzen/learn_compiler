# Chunk Research: chunk_dffc177f7413_0003

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 5197-7729

## Scope

This chunk is a contiguous slice of the generated `constexpr uint64_t POW10_SPLIT[][5]` table used by LLVM libc's Ryu-based long-double formatting path. It contains 2,533 table initializer rows and no declarations, functions, classes, preprocessor conditionals, namespace blocks, comments, or executable statements.

The table itself starts earlier at line 59 and continues far beyond this chunk until line 35958. The requested range begins in the middle of the `POW10_SPLIT` initializer and ends in the middle of the same initializer. Every visible row has the same shape:

```cpp
{uint64_limb_0, uint64_limb_1, uint64_limb_2, uint64_limb_3, uint64_limb_4},
```

The visible rows are five-limb fixed-point/mid-integer constants. The five limbs match `MID_INT_SIZE = 256 + 64`, i.e. `MID_INT_SIZE / 64 == 5`, declared earlier in the file.

## APIs And Data Defined

This chunk does not introduce a standalone API name. It contributes data to the already-open API object:

- `POW10_SPLIT`: a `constexpr uint64_t[][5]` table for positive-exponent power-of-ten split constants in the long-double Ryu table mode.

The associated constants and offset table are outside this chunk:

- `TABLE_SHIFT_CONST = 120` controls the fixed-point shift used with table values.
- `IDX_SIZE = 128` controls coarse exponent grouping.
- `MID_INT_SIZE = 320` controls the width of each table value.
- `POW10_OFFSET[]` maps an exponent-group index to the first `POW10_SPLIT` row for that group.

Using the visible `POW10_OFFSET[]` values and the fact that row zero is at line 60, this chunk covers `POW10_SPLIT` row indices 5137 through 7669. Those rows span the tail of exponent-group index 50 through part of index 61:

- Start: row 5137, equivalent to `POW10_OFFSET[50] + 103`.
- End: row 7669, equivalent to `POW10_OFFSET[61] + 92`.

Those mappings are inferred from nearby declarations, not encoded locally in this chunk.

## Control Flow

There is no control flow inside the requested range. Runtime selection happens in consumers.

In table mode, `FloatToString<T>::get_positive_block` in `sources/llvm-project/libc/src/__support/float_to_string.h` computes:

- `idx` from the binary exponent, rounded up by `IDX_SIZE`.
- `pos_exp = idx * IDX_SIZE`.
- `val = POW10_SPLIT[POW10_OFFSET[idx] + block_index]`.
- `shift_amount = TABLE_SHIFT_CONST + pos_exp - exponent`.

The retrieved `UInt<MID_INT_SIZE>` value is then passed to `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)` to compute a 9-digit decimal block. Therefore this chunk is passive data, but it participates in the positive-block path whenever the computed index and block fall into rows 5137-7669.

## State And Data Effects

The chunk has no direct state effects:

- no memory allocation;
- no mutation;
- no I/O;
- no locks;
- no branches;
- no calls.

Its indirect effect is compile-time and runtime data availability. Because `POW10_SPLIT` is `constexpr` in a header, each translation unit that includes the long-double table can use these constants for constant evaluation or emit/read the table data according to the compiler's linkage and optimization behavior.

The data is part of the "mega long double table" path selected by `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` in `float_to_string.h`. Without that configuration, the regular double-oriented `ryu_constants.h` or no-table calculation paths may be used instead.

## Dependencies

Visible and inferred dependencies:

- `hdr/stdint_proxy.h` provides the libc-local fixed-width integer types used by this header.
- `<stddef.h>` provides `size_t` for table sizing constants.
- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is defined.
- `UInt<MID_INT_SIZE>` in `float_to_string.h` must be constructible/assignable from a five-element `uint64_t` initializer row.
- `internal::mul_shift_mod_1e9` depends on the limb ordering and width of each row to compute decimal blocks correctly.
- `sources/llvm-project/libc/utils/mathtools/ryu_tablegen.py` is the generator source for these Ryu tables. Its long-double configuration uses `CONSTANT = 120`, `IDX_SIZE = 128`, `MANT_WIDTH = 112`, `EXP_WIDTH = 15`, and `MID_INT_SIZE = 256 + 64`.

The chunk's correctness depends on consistency among the generated rows, `POW10_OFFSET[]`, `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, and the consumer algorithm in `float_to_string.h`.

## Risks And Invariants

- Boundary risk: this range begins and ends inside `POW10_SPLIT`; neither the declaration nor the closing brace is visible in the chunk.
- Offset invariant: `POW10_OFFSET[idx] + block_index` must address the correct generated row. Any inserted, deleted, reordered, or malformed row in this chunk would shift all later rows and corrupt decimal conversion.
- Width invariant: every row must contain exactly five `uint64_t` limbs. A missing or extra limb would break initialization or change the interpreted mid-integer value.
- Numeric invariant: the values are generated constants, not human-derivable local logic. A single wrong literal may compile cleanly while causing incorrect last digits, wrong rounding behavior, or bad block extraction for affected long-double values.
- Configuration risk: this table is very large. Enabling `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` trades binary size for table lookup behavior.
- Header linkage risk: these are namespace-global `constexpr` definitions in a header. The file relies on C++ constexpr/linkage rules and include guards to avoid duplicate-definition problems.
- Portability risk: literals use the `u` suffix while many exceed 32-bit range. They are assigned to `uint64_t` elements, so normal C++ integer-literal typing should select a sufficiently wide unsigned type, but changing the destination type or generator suffixing would be risky.
- Synchronization risk: `ryu_tablegen.py` comments indicate the table is generated. Manual edits to only this chunk without regenerating offsets and companion tables could silently desynchronize the formatter.

## Unresolved Cross-Chunk References

- The file header, include guard, includes, and table-shape constants are before this chunk.
- The start of `POW10_SPLIT` and row indices before 5137 are before this chunk.
- The continuation of `POW10_SPLIT`, its closing brace, and the later `POW10_SPLIT_2` negative-exponent table are after this chunk.
- The exact semantic formula for each five-limb row is in `ryu_tablegen.py` and adjacent table-generation helpers, not visible in this data-only slice.
- Runtime consumers, feature-flag selection, `UInt<MID_INT_SIZE>` conversion behavior, and `mul_shift_mod_1e9` are outside this chunk in `float_to_string.h` and supporting bigint/math utilities.
