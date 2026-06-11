# Research: sources/babeltrace/src/cpp-common/bt2c/data-len.hpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/data-len.hpp`
- Purpose: strong type for bit lengths/offsets with arithmetic, comparison, and user-defined literals.
- Important symbols: `DataLen`, `fromBits()`, `fromBytes()`, `bits()`, `bytes()`, `extraBitCount()`, `isPowOfTwo()`, arithmetic operators, `_bits/_KiBits/_bytes/_MiBytes/...` literals.
- Dependencies/integration: uses `safeAdd/safeSub/safeMul` from `safe-ops.hpp`; intended for binary parsing code where “bits vs bytes” distinctions matter.
- Risks/study notes: overflow/underflow protection is only as strong as `safe-ops.hpp`; in non-debug builds those helpers still compute after debug-only assertions. `bytes()` floors silently when extra bits exist.
