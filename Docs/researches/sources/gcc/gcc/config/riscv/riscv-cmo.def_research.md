# Research: sources/gcc/gcc/config/riscv/riscv-cmo.def

## Purpose
This definition file declares RISC-V builtins related to cache-management operations and carry-less multiply support. It is not executable code; it is macro input used to generate builtin tables elsewhere in the RISC-V port.

## Important APIs/Data Structures
- Repeated `RISCV_BUILTIN(...)` entries define:
  - an internal builtin identifier suffix such as `clean_si` or `clmul_di`
  - a user-facing builtin name string such as `zicbom_cbo_clean`
  - a function type code such as `RISCV_VOID_FTYPE_VOID_PTR`
  - a predicate or condition tag such as `clean32`, `prefetchi64`, or `clmul_zbkc_or_zbc`
- The file groups entries by extension family: `zicbom`, `zicboz`, `zicbop`, `zbkc or zbc`, and `zbc`.

## Control Flow
There is no runtime control flow in this file. Control is instead provided by the includer: each macro invocation expands into builtin metadata, enum members, declarations, or dispatch tables depending on how `RISCV_BUILTIN` is defined at include time.

## Dependencies
The file depends on the includer to define `RISCV_BUILTIN` and on function-type identifiers from `riscv-ftypes.def`. The condition tags imply downstream code that checks XLEN-specific legality and extension enablement.

## Integration Points
- Supplies builtin declarations for cache block clean, flush, invalidate, and zero operations.
- Supplies builtin declarations for instruction prefetch operations.
- Supplies builtin declarations for carry-less multiply operations shared between crypto and bitmanip extension sets.

## Risks
Because this file is declarative, the main risks are metadata drift: wrong builtin names, wrong type codes, or wrong enablement predicates would generate incorrect frontend interfaces without an obvious local failure. The split between `si` and `di` variants also has to stay consistent with 32-bit and 64-bit backend support.

## Test/Build Signals
This file has no standalone tests or build logic. Failures surface when the macro includer generates duplicate identifiers, missing builtin declarations, or inconsistent enablement checks. User-visible signals would be missing builtin names or wrong type checking in frontend compilation.
