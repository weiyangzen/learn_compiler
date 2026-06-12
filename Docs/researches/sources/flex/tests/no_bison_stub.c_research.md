# Research: sources/flex/tests/no_bison_stub.c

## Purpose
This file is a fallback executable used when Bison is unavailable on the host. It lets the build system mark Bison-dependent tests as skipped instead of failed.

## Important APIs / Data Structures
The only meaningful API is `main`, which prints a skip explanation and returns the conventional skipped-test status code `77`.

## Control Flow
`main` ignores its arguments, prints a message telling the user to install Bison and rerun `configure && make check`, and exits with status `77`.

## Dependencies
It depends only on `<stdio.h>`. Its presence is coupled to build-system feature detection for Bison.

## Integration Points
This stub integrates with test harnesses that interpret exit code `77` as “skipped”. It replaces the real Bison-based executable in unsupported environments.

## Risks
If the harness does not understand exit code `77`, the skip can be misreported. The file intentionally provides no behavioral coverage of the underlying Bison tests.

## Test / Build Signals
Successful use means the executable builds without Bison and reports a skip rather than a failure. The exact printed guidance is part of the developer-facing signal.
