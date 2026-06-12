# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/test_sve_acle.h

## Purpose
This header is the local SVE ACLE asm-test harness. It supplies all wrapper macros, overload-selection helpers, and optional SME-related attributes that the `.c` tests depend on. It exists so each asm-focused test can be written as a short intrinsic call plus an inline assembly regex comment, while the shared macros generate ABI-correct wrappers for both C and C++ modes.

## Important APIs/Data Structures
- Core selection helpers: `INVOKE`, `SM_ATTR`, `ZA_ATTR`, `ZT0_ATTR`, `ATTR`, and `PROTO` control overload selection and function attributes across test modes.
- Wrapper-macro families: the header defines a large catalog including `TEST_UNIFORM_Z`, `TEST_UNIFORM_P`, `TEST_TRIPLE_Z`, `TEST_TRIPLE_ZX`, `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, load/store helpers, predicate helpers, and tuple/count-register helpers.
- Data structures and ABI-facing types come from SVE/SME headers: `svbool_t`, `svcount_t`, vector typedefs such as `svfloat32_t`, tuple predicates like `svboolx2_t`, and `fpm_t` placeholders used by some tests.
- Register-constrained locals such as `register svcount_t pn0 __asm("pn0")` and `register ZTYPE z0 __asm("z0")` are important because many asm tests depend on forcing a particular architectural register class.

## Control Flow
The control flow is macro-driven. A test source expands one of the wrapper macros, `PROTO` emits the declaration with optional streaming/ZA/ZT0 attributes, `INVOKE` chooses either the fully typed or overloaded intrinsic spelling depending on compile flags, the intrinsic expression runs, and the wrapper returns either the mutated vector/predicate or a temporary result variable. Several macros also pre-bind architectural registers with `__asm(...)` names and place empty inline asm barriers around them so GCC cannot optimize away the register allocation that the surrounding regex expects.

## Dependencies
- Direct include: `arm_neon_sve_bridge.h`, which provides the SVE/Neon bridge types and transitively the SVE ACLE type universe used by the macros.
- Compile-time mode dependencies: `TEST_OVERLOADS` or `TEST_FULL` must be defined or preprocessing fails at `#error`.
- Optional attribute dependencies: `STREAMING_COMPATIBLE`, `STREAMING`, `SHARED_ZA`, and `SHARED_ZT0` alter emitted function attributes and therefore affect valid code generation in downstream tests.

## Integration Points
- Every listed `.c` file includes this header and relies on its macro ABI, so any macro signature change here cascades into many asm checks at once.
- The `INVOKE` split is the bridge between typed spellings like `svsub_f32_m` and overloaded spellings like `svsub_m`; integration with GCC’s front end is validated by compiling the same source under different `-DTEST_*` modes.
- Register-binding and attribute macros integrate the tests with AArch64 backend register allocation and SME calling-convention code paths, even when a particular source only exercises SVE instructions.

## Risks
- This header is a single point of failure: changing a macro parameter list, return convention, or attribute expansion can invalidate many tests at once, often with misleading downstream asm diffs.
- The register-forcing helpers rely on inline-asm barriers and hardcoded register names; if GCC changes how it models these constructs, some tests may fail for harness reasons rather than intrinsic-lowering bugs.
- The `INVOKE` split assumes exactly one of `TEST_OVERLOADS` or `TEST_FULL`; adding new modes without updating the header can silently skew coverage or trigger preprocessor failure.

## Test/Build Signals
- Build signal: preprocessing requires a mode macro (`TEST_OVERLOADS` or `TEST_FULL`) and optionally consumes streaming/ZA/ZT0 feature defines.
- Test signal: although the header itself has no `dg-final` directive, its macro expansions are what make the downstream `check-function-bodies` regex checks meaningful.
- Size signal: the header spans 809 lines and defines 73 `TEST_*` macros, indicating broad reuse across the SVE asm tests.
