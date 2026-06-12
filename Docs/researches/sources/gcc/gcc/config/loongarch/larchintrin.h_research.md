# Research: sources/gcc/gcc/config/loongarch/larchintrin.h

## Purpose
This header exposes LoongArch base intrinsics to C/C++ users. It provides inline wrappers and macros around GCC builtins for timer reads, CSR/IOCSR access, cache and page-table operations, assertions, CRC instructions, floating-point control, reciprocal estimate instructions, barriers, syscalls, and breakpoints, gated by architecture feature macros.

## Important APIs/Data Structures
- Public structs:
  - `__drdtime_t` with `unsigned long dvalue` and `unsigned long dtimeid`
  - `__rdtime_t` with `unsigned int value` and `unsigned int timeid`
- Inline functions/macros include:
  - time reads: `__rdtime_d`, `__rdtimeh_w`, `__rdtimel_w`
  - FCSR access: `__movfcsr2gr`, `__movgr2fcsr`
  - cache ops: `__cacop_d` or `__cacop_w`
  - CPU config: `__cpucfg`
  - assertions: `__asrtle_d`, `__asrtgt_d`
  - page-table ops: `__lddir_d`, `__ldpte_d`
  - CRC/CRCC intrinsics for byte/half/word/dword forms
  - CSR access: `__csrrd_w`, `__csrwr_w`, `__csrxchg_w`, and 64-bit `*_d` variants
  - IOCSR accessors: `__iocsrrd_*`, `__iocsrwr_*`
  - reciprocal estimate instructions: `__frecipe_s`, `__frecipe_d`, `__frsqrte_s`, `__frsqrte_d`
  - barriers/traps: `__dbar`, `__ibar`, `__syscall`, `__break`
- Feature guards:
  - `__loongarch64`
  - `__loongarch_grlen == 64/32`
  - `__loongarch_hard_float`
  - `__loongarch_frecipe`

## Control Flow
- The header uses preprocessor gating rather than runtime branching.
- Inclusion flow:
  - defines the two result structs
  - exposes `extern "C"` for C++ consumers
  - conditionally declares inline functions/macros depending on target feature macros
- Inline wrappers generally do one of two things:
  - embed literal assembly with output constraints, as in `__rdtime_*`
  - call the corresponding `__builtin_loongarch_*` builtin directly and return its value
- The 64-bit-only sections guard instructions unavailable on 32-bit LoongArch targets.

## Dependencies
- GCC support for LoongArch builtins named `__builtin_loongarch_*`.
- Predefined target macros supplied by the compiler when compiling for supported LoongArch variants.
- C/C++ compiler support for GNU inline attributes and inline assembly syntax.

## Integration Points
- This header is the user-facing API layer between C/C++ source code and the backend’s builtin expansion for LoongArch instructions.
- The naming and signatures must stay synchronized with backend builtin definitions and ISA feature macros.
- Feature guards let one installed header serve multiple LoongArch configurations while exposing only supported intrinsics.

## Risks
- The header is tightly coupled to builtin names; renaming or removing backend builtins will break source compatibility immediately.
- Conditional exposure via preprocessor macros can cause portability issues if consumer code assumes an intrinsic exists on all LoongArch variants.
- Inline assembly timer wrappers rely on exact operand constraints and register types; ABI or compiler-constraint drift would be hard to diagnose.
- Macro wrappers provide little type-safety beyond builtin signatures, so misuse of immediate fields like `ui5`, `ui14`, or `ui15` may only fail later in compilation.

## Test/Build Signals
- Successful inclusion depends on GCC defining the expected target feature macros and builtin names.
- Compile-only tests should verify that guarded intrinsics appear or disappear under the correct `__loongarch*` configurations.
- Assembly scan tests are a natural fit because many wrappers correspond one-to-one with specific instructions.
- The header has no runtime harness; most validation is through frontend/builtin compilation coverage.
