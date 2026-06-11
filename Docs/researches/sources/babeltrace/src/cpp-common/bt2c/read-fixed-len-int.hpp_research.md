# Research: sources/babeltrace/src/cpp-common/bt2c/read-fixed-len-int.hpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/read-fixed-len-int.hpp`
- Purpose: fixed-size integer readers from raw byte buffers, with endian-aware variants.
- Important symbols: `readFixedLenInt()`, `readFixedLenIntLe()`, `readFixedLenIntBe()`.
- Dependencies/integration: uses `std::memcpy` plus endian helpers from `endian.hpp`; ideal for binary decoding without alignment assumptions.
- Risks/study notes: only integral `IntT` is allowed; callers must guarantee `buf` has at least `sizeof(IntT)` bytes.
