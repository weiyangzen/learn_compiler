# Research: sources/dtc/VERSION.txt

## Purpose
Provides the base release version string for the dtc build system.

## Important APIs/Data Structures
- The file contains a single version literal: `1.7.2`.
- The top-level makefile reads it into `DTC_VERSION`.

## Control Flow
- No executable logic.
- The top-level makefile concatenates this value with optional local-version suffixes and emits `version_gen.h`.

## Dependencies
- Consumed by build tooling rather than C source directly.

## Integration Points
- Feeds `dtc_version` construction in `sources/dtc/Makefile`.
- Impacts version/help output of produced binaries via generated headers.

## Risks
- If this file and release tagging drift apart, binary version reporting becomes misleading.
- The one-line format is simple but unvalidated here; malformed content would flow straight into generated version strings.

## Test/Build Signals
- Build-time signal only: it is read by the make build.
- Runtime validation would surface indirectly through `dtc --version` output, though that command path is not shown in the listed dtc tests/configuration subset.
