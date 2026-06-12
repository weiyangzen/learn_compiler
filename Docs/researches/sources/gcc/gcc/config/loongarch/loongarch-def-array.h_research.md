# Research: sources/gcc/gcc/config/loongarch/loongarch-def-array.h

## Purpose
This header defines a tiny fixed-size array wrapper used to construct LoongArch static property tables with fluent `.set(...)` initialization. It provides a lightweight alternative to `std::array` for target configuration data that must live comfortably inside GCC’s build environment.

## Important APIs/data structures
- `template <class T, int N> class loongarch_def_array`
- `T arr[N]`: internal storage.
- `operator[](int)`: mutable and const element accessors.
- `set(int idx, T&& value)`: assigns one slot and returns the array by value to enable chained initialization.

## Control flow
The class has trivial control flow. Construction zero-initializes `arr`. Consumers typically create a temporary `loongarch_def_array`, call `.set(...)` repeatedly in a chained expression, and assign the resulting value to a global table.

## Dependencies
- No explicit includes beyond its own guard; it is intentionally standalone.
- Used heavily by `loongarch-def.h` and `loongarch-def.cc`.

## Integration points
- Underpins nearly every static LoongArch lookup table: architecture names, tuning names, ISA presets, cache data, alignment presets, and ABI-minimum ISA matrices.
- Allows table definitions in `loongarch-def.cc` to read declaratively without depending on the full C++ standard library.

## Risks
- `set()` returns by value rather than reference, so chaining relies on cheap copies and compiler optimization. That is fine for small static tables but is a deliberate tradeoff.
- There is no bounds checking in `operator[]` or `set()`, so enum/table-size mismatches become undefined behavior.
- Move-only types would be awkward because the class stores plain `T arr[N]` and copies the array on chained `set()` returns.

## Test/build signals
- This header is too small for direct runtime tests; confidence comes from successful compilation and correct initialization of the property tables that use it.
- Any enum size changes in `loongarch-def.h` that are not reflected in table initializers will surface as missing entries or runtime misuse rather than immediate diagnostics.
