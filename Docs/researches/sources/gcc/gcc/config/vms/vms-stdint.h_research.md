# Research: sources/gcc/gcc/config/vms/vms-stdint.h

## Purpose
`vms-stdint.h` defines the target-specific C type strings GCC should use when synthesizing `<stdint.h>` and related integer typedefs for VMS systems.

## Important APIs/Data Structures
- Macro definitions for exact-width integer types:
  - `INT8_TYPE`, `INT16_TYPE`, `INT32_TYPE`, `INT64_TYPE`
  - `UINT8_TYPE`, `UINT16_TYPE`, `UINT32_TYPE`, `UINT64_TYPE`
- Least-width and fast-width counterparts:
  - `INT_LEAST*`, `UINT_LEAST*`
  - `INT_FAST*`, `UINT_FAST*`
- Other fixed ABI choices:
  - `SIG_ATOMIC_TYPE`
  - `INTPTR_TYPE`
  - `UINTPTR_TYPE`

## Control Flow
- There is no runtime control flow. GCC includes these macro strings during target configuration to decide which language-level typedef names to expose in generated headers and builtin type machinery.

## Dependencies
- Consumed by GCC’s stdint-generation infrastructure.
- Must remain consistent with VMS ABI choices in `vms.h`, especially pointer representation and scalar widths.

## Integration Points
- Defines the integer-type surface that user code sees through `<stdint.h>`.
- Complements `vms.h`, which separately defines `SIZE_TYPE`, `PTRDIFF_TYPE`, and pointer-size policy for the core target.

## Risks
- `INTPTR_TYPE` and `UINTPTR_TYPE` are fixed here to 64-bit `long long` forms, so any mismatch with effective pointer semantics elsewhere would create ABI confusion.
- Because these are string macros consumed by GCC internals, typographical drift can break startup or typedef synthesis in non-obvious ways.

## Test/Build Signals
- Build signal: target initialization should accept each string as a valid GCC type name.
- ABI signal: compile-time tests for `sizeof` on `stdint.h` types, especially `intptr_t`, are the direct validation path.
- Consistency signal: pointer-size option tests should ensure VMS pointer-mode behavior and exposed typedefs remain coherent from the user perspective.
