# Research: sources/automake/maintainer/syntax-checks.mk

## Purpose
- GNU make fragment that defines the Automake maintainer lint suite and binds many repository-specific syntax checks into the `maintainer-check` and `syntax-check` targets.

## Important APIs/Data Structures
- `xtests`, `xdefs`, and `ams` collect the shell tests, helper definitions, and Makefile fragments scanned by the lint rules.
- `syntax_check_rules` and `sc_tests_plain_check_rules` are the core rule registries that determine what `maintainer-check` executes.
- Each `sc_*` target encodes one repository policy, typically as a grep/sed/find pipeline that exits non-zero on a forbidden pattern.

## Control Flow
- Builds the file lists up front, then wires every `sc_*` rule under `maintainer-check` and `syntax-check`.
- Many checks first filter comments or heredocs, then search for suspicious constructs, and finally emit repository-specific remediation text.
- Some checks depend on prior test runs or generated scripts, so the fragment includes guard rules such as `sc_ensure_testsuite_has_run` and binary prerequisites.

## Dependencies
- GNU make, GNU grep with `-Pzo`, sed, find, diff, and generated Automake scripts such as `bin/automake` and `bin/aclocal`.
- The Automake test harness layout under `t/`, `t/ax/`, and `contrib/t/`.

## Integration Points
- Acts as policy glue between the Automake source tree and its maintainer QA workflow.
- Its file enumerations and grep exceptions are tightly coupled to exact filenames and helper conventions in the testsuite and build system.

## Risks
- The checks are intentionally repository-specific; renames or new helper idioms can create false positives until this file is updated.
- GNU grep and GNU make assumptions reduce portability and can block contributors on non-matching toolchains.
- Many rules use regex-based heuristics rather than syntax-aware parsers, so edge cases can slip through or be flagged incorrectly.

## Test/Build Signals
- Running `make maintainer-check` or `make syntax-check` is the primary validation path.
- Dependencies on built scripts and prior test logs indicate this fragment validates both source style and observed test/build behavior.
