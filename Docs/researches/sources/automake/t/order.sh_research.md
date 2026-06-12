# Research: sources/automake/t/order.sh

## Purpose
Make sure AC_DEFUN is handled correctly. This test isn't named very well. Report from Jim Meyering. It uses a minimal generated project to verify the resulting Automake, Autoconf, or make behavior end to end.

## Important APIs/Data Structures
The file sources `test-init.sh`, so it depends on the standard Automake shell harness, helper functions, and environment variables exported there. Its primary harness entry points are `$ACLOCAL`, which drive the aclocal/autoconf/automake/make pipeline for the temporary fixture.

## Control Flow
The script begins by loading the shared harness and writing the smallest possible `configure.ac`, `Makefile.am`, and support files needed to reproduce the target scenario. It then runs the relevant Autotools commands in the order required by the case so Automake either generates its outputs or fails in a controlled way. The final phase checks file presence, file contents, diagnostic fragments, or summary counts and relies on shell exit status to mark success or failure.

## Dependencies
The test depends on the repository’s Automake shell harness plus the external Autotools commands invoked through harness variables rather than fixed binary names. Observable artifacts include `configure.ac`, so the test is sensitive to both generated file layout and tool diagnostics.

## Integration Points
This file integrates with Automake through generated `Makefile.in` rules and the temporary Autotools project it builds around the scenario.

## Risks
The checks are intentionally sensitive to generated text, file names, and rule layout, so semantically harmless output churn can still break the test.

## Test/Build Signals
A passing result requires the Autotools and make pipeline to exit with the status expected by the fixture before the final assertions run.
