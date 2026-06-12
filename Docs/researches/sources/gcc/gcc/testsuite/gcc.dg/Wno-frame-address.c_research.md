# Research: sources/gcc/gcc/testsuite/gcc.dg/Wno-frame-address.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wno-frame-address` diagnostic behavior using the source pattern encoded in `Wno-frame-address.c`. Verify that -Wframe-address is not enabled by default by enabling -Werror and verifying the test still compiles. The harness fixes compiler mode with `-Werror`.

## Important APIs/Data Structures
Headers: `Wframe-address.c`.

## Control Flow
The testcase relies on top-level declarations and expressions rather than meaningful runtime execution.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Werror`. Skip rules are encoded in the test metadata to avoid unsupported configurations.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wno-frame-address` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule. Target gating means behavior may legitimately vary across architectures or runtime environments.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Werror. `dg-skip-if` directives are present. The signal is successful compilation under the selected warning mode without unexpected diagnostics.
