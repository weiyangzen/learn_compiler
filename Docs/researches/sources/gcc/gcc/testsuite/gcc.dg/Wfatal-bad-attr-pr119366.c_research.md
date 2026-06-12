# Research: sources/gcc/gcc/testsuite/gcc.dg/Wfatal-bad-attr-pr119366.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wfatal-bad-attr` diagnostic behavior using the source pattern encoded in `Wfatal-bad-attr-pr119366.c`. Verify that we don't crash if we bail out with a fatal error while an on-stack attribute_urlifier is active (PR c/119366). The harness fixes compiler mode with `-Wfatal-errors -Werror=attributes`.

## Important APIs/Data Structures
Primary declared or defined functions: `foo`. Key source forms: attribute annotations.

## Control Flow
There is no runtime-oriented body logic; the test is driven mostly by declarations and prototypes whose shape alone should trigger or suppress diagnostics. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wfatal-errors -Werror=attributes`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wfatal-bad-attr` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-options`: -Wfatal-errors -Werror=attributes. Expected diagnostic counts: `error=1`, `message=2`. Representative expected text: `'this_does_not_exist' attribute directive ignored`; `some warnings being treated as errors`; `terminated due to -Wfatal-errors`.
