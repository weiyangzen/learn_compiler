# Research: sources/automake/t/objext-pr10128.sh

## Purpose
Test for automake bug#10128: $(OBJEXT) redefinition causes $(foo_OBJECTS) to be defined as empty. It uses a minimal generated project to verify the resulting Automake, Autoconf, or make behavior end to end.

## Important APIs/Data Structures
The file sources `test-init.sh`, so it depends on the standard Automake shell harness, helper functions, and environment variables exported there. Its primary harness entry points are `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$MAKE`, which drive the aclocal/autoconf/automake/make pipeline for the temporary fixture. The main data structures under test are the embedded `Makefile.am` variable assignments such as `LINK`, `OBJEXT`, `EXEEXT`, `noinst_PROGRAMS`, `foo_SOURCES`, `zardoz_SOURCES`, because those names determine what Automake emits or warns about.

## Control Flow
The script begins by loading the shared harness and writing the smallest possible `configure.ac`, `Makefile.am`, and support files needed to reproduce the target scenario. It then runs the relevant Autotools commands in the order required by the case so Automake either generates its outputs or fails in a controlled way. For scenarios that need runtime validation, it invokes `make` or `run_make` targets such as `all`, `check`, `install`, `distcheck`, or purpose-built helper targets to exercise the generated rules. The final phase checks file presence, file contents, diagnostic fragments, or summary counts and relies on shell exit status to mark success or failure.

## Dependencies
The test depends on the repository’s Automake shell harness plus the external Autotools commands invoked through harness variables rather than fixed binary names. Observable artifacts include `configure.ac`, `Makefile.am`, so the test is sensitive to both generated file layout and tool diagnostics. The fixture explicitly relies on macro-level features such as `AC_OUTPUT`, which anchor the scenario to language support, output generation, Libtool, or package-detection behavior.

## Integration Points
This file integrates with Automake through generated `Makefile.in` rules and the temporary Autotools project it builds around the scenario. When the script runs `./configure`, it explicitly validates the handoff from Autoconf-generated configuration to Automake-generated make rules.

## Risks
The checks are intentionally sensitive to generated text, file names, and rule layout, so semantically harmless output churn can still break the test.

## Test/Build Signals
A passing result requires the Autotools and make pipeline to exit with the status expected by the fixture before the final assertions run.
