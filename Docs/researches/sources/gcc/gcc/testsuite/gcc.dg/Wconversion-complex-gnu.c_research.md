# Research: sources/gcc/gcc/testsuite/gcc.dg/Wconversion-complex-gnu.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wconversion-complex-gnu` diagnostic behavior using the source pattern encoded in `Wconversion-complex-gnu.c`. PR c/48956: Test for diagnostics for implicit conversions involving complex types.  See also Wconversion-complex-c99.c. These tests cover integer complex values (which are GNU extensions). The harness fixes compiler mode with ` -std=gnu99 -Wconversion `.

## Important APIs/Data Structures
Primary declared or defined functions: `fsi`, `fui`, `ffloat`, `fsic`, `fuic`, `ffloatc`, `var_float_to_int`, `var_complex_to_real`, `const_float_to_int`, `const_complex_int_to_real_int`, `const_complex_int_narrowing`. Headers: `limits.h`. Key source forms: complex-number types.

## Control Flow
Control flow is carried by 5 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: ` -std=gnu99 -Wconversion `. Effective-target gating: `int32plus`, `double64plus`. Skip rules are encoded in the test metadata to avoid unsupported configurations.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wconversion-complex-gnu` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule. Target gating means behavior may legitimately vary across architectures or runtime environments.

## Test/Build Signals
`dg-do`: compile. `dg-options`:  -std=gnu99 -Wconversion . `dg-require-effective-target`: int32plus, double64plus. `dg-skip-if` directives are present. Expected diagnostic counts: `warning=33`. Representative expected text: `conversion`; `conversion`; `conversion`.
