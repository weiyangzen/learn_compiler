# Research: sources/babeltrace/src/cpp-common/bt2c/reverse-fixed-len-int-bits.hpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/reverse-fixed-len-int-bits.hpp`
- Purpose: reverses the lowest `len` bits of a 64-bit integer, with sign-extension behavior for signed outputs.
- Important symbols: `internal::swapBits`, `reverseFixedLenIntBits(const ValT, DataLen)`.
- Dependencies/integration: uses `DataLen` and bit-manipulation masks derived from Knuth-style bit-swapping.
- Risks/study notes: only 64-bit integer types are accepted (`sizeof(val) == 8`); documented precondition is `len <= 64`, but `len == 0` would make the final right shift by 64, which is undefined.
