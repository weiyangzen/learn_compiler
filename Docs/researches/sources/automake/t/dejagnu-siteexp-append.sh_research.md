# Research: sources/automake/t/dejagnu-siteexp-append.sh

## Purpose
Check that the files in $(EXTRA_DEJAGNU_SITE_CONFIG) get appended to site.exp in the same order in which they're listed in that variable.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `AUTOMAKE_OPTIONS`, `DEJATOOL`, `EXTRA_DEJAGNU_SITE_CONFIG`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `foo.exp`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `sed`, `diff`, `rm`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- DejaGnu support is part of the surface area here, so the script checks files that the test-driver layer later consumes.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- DejaGnu helper generation is easy to regress because ordering, append/extend semantics, and user edits all feed the same output files.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `diff expected obtained`.
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
