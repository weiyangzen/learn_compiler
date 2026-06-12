# Research: sources/gcc/gcc/testsuite/gcc.dg/Wframe-larger-than.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wframe-larger-than` diagnostic behavior using the source pattern encoded in `Wframe-larger-than.c`. Test -Wframe-larger-than for warning when the frame size is bigger than specified. Origin: Seongbae Park <seongbae.park@gmail.com> The harness fixes compiler mode with `-Wframe-larger-than=2048`.

## Important APIs/Data Structures
Primary declared or defined functions: `func`, `foo`. Key source forms: array indexing or declarators.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wframe-larger-than=2048`. Skip rules are encoded in the test metadata to avoid unsupported configurations.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wframe-larger-than` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule. Target gating means behavior may legitimately vary across architectures or runtime environments.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wframe-larger-than=2048. `dg-skip-if` directives are present. Expected diagnostic counts: `warning=1`. Representative expected text: `the frame size of .* bytes is larger than 2048 bytes`.
