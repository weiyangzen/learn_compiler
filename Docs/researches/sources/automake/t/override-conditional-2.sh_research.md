# Research: sources/automake/t/override-conditional-2.sh

## Purpose
Test that conditional overrides are diagnosed. Once that is fixed, the test should succeed. It is expected to drive an Automake failure path and then verify the resulting diagnostic contract.

## Important APIs/Data Structures
The file sources `test-init.sh`, so it depends on the standard Automake shell harness, helper functions, and environment variables exported there. Its primary harness entry points are `$ACLOCAL`, which drive the aclocal/autoconf/automake/make pipeline for the temporary fixture. Assertions are mostly expressed with `grep`-style checks over `Makefile.in`, `stdout`, `stderr`, logs, or installed files, so textual output is treated as a stable interface.

## Control Flow
The script begins by loading the shared harness and writing the smallest possible `configure.ac`, `Makefile.am`, and support files needed to reproduce the target scenario. It then runs the relevant Autotools commands in the order required by the case so Automake either generates its outputs or fails in a controlled way. The final phase checks file presence, file contents, diagnostic fragments, or summary counts and relies on shell exit status to mark success or failure.

## Dependencies
The test depends on the repository’s Automake shell harness plus the external Autotools commands invoked through harness variables rather than fixed binary names. Observable artifacts include `configure.ac`, `Makefile.am`, `stderr`, so the test is sensitive to both generated file layout and tool diagnostics.

## Integration Points
This file probes how user-defined targets override or coexist with Automake’s built-in targets, so it sits on the boundary between user make fragments and generated rule sets.

## Risks
The checks are intentionally sensitive to generated text, file names, and rule layout, so semantically harmless output churn can still break the test. Several assertions match exact diagnostics in captured output streams, so wording changes and warning-class refactors are visible regressions for this case. The script contains branchy shell logic, so some failures are path-dependent on tool availability, platform details, or harness configuration.

## Test/Build Signals
A passing result requires `AUTOMAKE_fails` to observe the expected Automake failure rather than an unexpected successful generation. The terminal pass/fail decision is usually finalized by content checks over generated files or captured output streams, which encode the exact observable contract being asserted.
