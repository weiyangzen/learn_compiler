# Research: sources/gcc/gcc/config/s390/htmintrin.h

## Purpose
`htmintrin.h` is the base S/390 hardware transactional memory header. It defines the condition-code constants and the transaction diagnostic block layout used by HTM intrinsics and compatibility wrappers.

## Important APIs/Data Structures
- Transaction begin result constants:
  - `_HTM_TBEGIN_STARTED`
  - `_HTM_TBEGIN_INDETERMINATE`
  - `_HTM_TBEGIN_TRANSIENT`
  - `_HTM_TBEGIN_PERSISTENT`
- Abort-code boundary:
  - `_HTM_FIRST_USER_ABORT_CODE`
- Diagnostic structure:
  - `struct __htm_tdb`
  - Fields include `format`, `flags`, `nesting_depth`, `abort_code`, `conflict_token`, `atia`, `eaid`, `dxc`, `program_int_id`, `exception_id`, `bea`, and `gprs[16]`.
  - Declared `__packed__` and `__aligned__(8)` to preserve architecture-defined layout.

## Control Flow
- This header has no executable logic. Its role is declarative:
  - expose transaction status code constants,
  - reserve machine abort-code space below the user threshold,
  - define the exact memory layout that runtime/compiler intrinsics interpret.

## Dependencies
- No includes other than the include guard machinery.
- The structure layout is documented in comments as matching the S/390 Principles of Operation definition.
- Downstream code, especially `htmxlintrin.h`, depends on this struct and constant set.

## Integration Points
- Serves as the canonical type/constant layer for S/390 HTM support headers.
- User code or wrappers can allocate a `__htm_tdb` and pass it to compiler builtins that fill transaction diagnostics.
- Compatibility intrinsics in `htmxlintrin.h` inspect `format`, `abort_code`, `nesting_depth`, and `atia` from this struct.

## Risks
- This file is ABI-sensitive: field order, packing, and alignment must match the hardware specification exactly.
- Any mismatch would silently corrupt transaction-diagnostic interpretation across all HTM helper APIs.
- The comments indicate machine-reserved abort-code ranges; wrappers must respect that boundary when generating user aborts.

## Test/Build Signals
- Build-time signal is mainly layout correctness and header self-containment.
- Useful validation signals would include:
  - compile-time size/alignment/offset checks for `struct __htm_tdb`,
  - integration tests confirming builtins and compatibility wrappers read expected fields,
  - C and C++ include tests to ensure the header remains standalone.

