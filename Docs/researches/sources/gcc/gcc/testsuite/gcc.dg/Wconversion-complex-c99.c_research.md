# Research: sources/gcc/gcc/testsuite/gcc.dg/Wconversion-complex-c99.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wconversion-complex-c99` diagnostic behavior using the source pattern encoded in `Wconversion-complex-c99.c`. PR c/48956: Test for diagnostics for implicit conversions from complex to real types and narrowing conversions of complex types. Architecture restrictions taken from Wconversion-real-integer.c. Likewise, the magic value 16777217. A number which does not fit into float. The harness fixes compiler mode with ` -std=c99 -pedantic -Wconversion -fno-trapping-math`.

## Important APIs/Data Structures
Macros: `MAX_FLOAT_PLUS`. Primary declared or defined functions: `ffloatc`, `fdoublec`, `ffloat`, `fdouble`, `fsi`, `fui`, `var_complex_to_real`, `var_complex_narrowing`, `var_complex_to_int`, `const_complex_to_real`, `const_complex_to_int`, `const_complex_narrowing`. GCC/library built-ins under test: `__builtin_complex`. Key source forms: complex-number types.

## Control Flow
Control flow is carried by 6 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: ` -std=c99 -pedantic -Wconversion -fno-trapping-math`. Effective-target gating: `int32plus`, `double64plus`. Skip rules are encoded in the test metadata to avoid unsupported configurations. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wconversion-complex-c99` path. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule. Target gating means behavior may legitimately vary across architectures or runtime environments.

## Test/Build Signals
`dg-do`: compile. `dg-options`:  -std=c99 -pedantic -Wconversion -fno-trapping-math. `dg-require-effective-target`: int32plus, double64plus. `dg-skip-if` directives are present. Expected diagnostic counts: `warning=33`. Representative expected text: `conversion`; `conversion`; `conversion`.
