# Research: sources/automake/t/parallel-tests-concurrency-2.sh

## Purpose
Check parallel-tests features: - concurrent program compilation and testing (with EXTRA_PROGRAMS). It uses a minimal generated project to verify the resulting Automake, Autoconf, or make behavior end to end. The script also pushes the scenario through `make distcheck` so distribution packaging and VPATH behavior are part of the contract.

## Important APIs/Data Structures
The file sources `test-init.sh`, so it depends on the standard Automake shell harness, helper functions, and environment variables exported there. Its primary harness entry points are `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$MAKE`, which drive the aclocal/autoconf/automake/make pipeline for the temporary fixture. Shell-side control data flows through variables like `required`, which parameterize alternative paths, expected outputs, or generated helper content.

## Control Flow
The script begins by loading the shared harness and writing the smallest possible `configure.ac`, `Makefile.am`, and support files needed to reproduce the target scenario. It then runs the relevant Autotools commands in the order required by the case so Automake either generates its outputs or fails in a controlled way. For scenarios that need runtime validation, it invokes `make` or `run_make` targets such as `all`, `check`, `install`, `distcheck`, or purpose-built helper targets to exercise the generated rules. The final phase checks file presence, file contents, diagnostic fragments, or summary counts and relies on shell exit status to mark success or failure.

## Dependencies
The test depends on the repository’s Automake shell harness plus the external Autotools commands invoked through harness variables rather than fixed binary names. Observable artifacts include `configure.ac`, `Makefile.am`, so the test is sensitive to both generated file layout and tool diagnostics. The fixture explicitly relies on macro-level features such as `AC_OUTPUT`, `AC_PROG_CC`, which anchor the scenario to language support, output generation, Libtool, or package-detection behavior.

## Integration Points
This file plugs directly into Automake’s parallel test harness generation around `TESTS`, per-test `.log` files, `TEST_LOGS`, `RECHECK_LOGS`, and `test-suite.log` summary behavior. When the script runs `./configure`, it explicitly validates the handoff from Autoconf-generated configuration to Automake-generated make rules. Because the scenario runs `make distcheck`, it also covers out-of-tree distribution builds, packaging, install, uninstall, and cleanup behavior.

## Risks
The checks are intentionally sensitive to generated text, file names, and rule layout, so semantically harmless output churn can still break the test. `distcheck` broadens the failure surface to packaging, VPATH, and installability concerns beyond the narrower parser or generator edge being targeted. The script contains branchy shell logic, so some failures are path-dependent on tool availability, platform details, or harness configuration.

## Test/Build Signals
A passing result requires the Autotools and make pipeline to exit with the status expected by the fixture before the final assertions run. `make distcheck` is an explicit build signal here, so packaging, VPATH, and install/uninstall phases are part of what counts as success.
