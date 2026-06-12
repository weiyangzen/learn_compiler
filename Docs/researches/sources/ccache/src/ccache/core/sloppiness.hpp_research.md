# Research: sources/ccache/src/ccache/core/sloppiness.hpp
## Purpose
Defines the `Sloppy` option bitset that relaxes correctness checks in exchange for more cache hits or lower hashing overhead.

## Important APIs/Data Structures
- `enum class Sloppy : uint32_t` includes options such as `time_macros`, `file_stat_matches`, `system_headers`, `clang_index_store`, `modules`, `gcno_cwd`, and `incbin`.
- `using Sloppiness = util::BitSet<Sloppy>;`

## Control Flow
- This file contains no behavior, but its flags gate branches in hashing, manifest matching, argument hashing, and compiler-mode checks elsewhere in ccache.

## Dependencies
- Depends on the generic `util::BitSet` helper and standard integer/string types.

## Integration Points
- `Config::sloppiness()` consumers use these exact bits to adjust manifest matching and source hashing.

## Risks
- Many flags intentionally weaken reproducibility guarantees; adding new ones requires very clear semantics because they directly affect cache correctness.

## Test/Build Signals
- The comments describe the contract for each bit, which is important because external config parsing likely maps string names onto these values.
