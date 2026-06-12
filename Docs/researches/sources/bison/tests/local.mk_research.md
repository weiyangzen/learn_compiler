# Research: sources/bison/tests/local.mk

Purpose
- Automake fragment that defines how the Bison testsuite is distributed, generated, executed, cleaned, and run under stricter maintainer modes.

Important APIs/Data Structures
- Defines `EXTRA_DIST`, `DISTCLEANFILES`, `MAINTAINERCLEANFILES`, `TESTSUITE_AT`, `TESTSUITE`, `AUTOTEST`, `AUTOTESTFLAGS`, `RUN_TESTSUITE`, and `RUN_TESTSUITE_deps`.
- Declares phony targets such as `update-tests`, `recheck`, `check-tests`, `maintainer-check`, `maintainer-check-push`, `maintainer-check-xml`, and `maintainer-check-release`.

Control Flow
- Generates `package.m4` from `configure`, then builds the consolidated `testsuite` script from `testsuite.at` plus the listed `.at` fragments using `autom4te`.
- `check-tests` and related targets run the generated testsuite inside `tests/` so logs land under `testsuite.dir`.
- `recheck` parses failing test numbers from previous logs and reruns only those cases.
- Maintainer targets add dimensions such as compiling C as C++, POSIX mode, Valgrind, push parsing, and XML output.

Dependencies
- Depends on Automake/Autotest tooling, Perl, shell utilities, `build-aux/update-test`, the configured `BISON` binary, and the `.at` test fragments listed in `TESTSUITE_AT`.

Integration Points
- This is the glue between the source tree and the generated Autotest harness for Bison.
- It also controls distribution and cleanup behavior for generated test artifacts.

Risks
- The file hardcodes many make-time conventions and external tools; any rename or path drift in test fragments or scripts will break testsuite generation.
- `update-tests` intentionally rewrites expectations from recent logs, which is powerful but risky if used on incorrect results.

Test/Build Signals
- The file itself is a build/test signal: it defines the canonical test entry points for developers and CI.
- Successful `check-tests`, `recheck`, and maintainer modes validate both the generated testsuite and a broad set of parser/runtime configurations.
