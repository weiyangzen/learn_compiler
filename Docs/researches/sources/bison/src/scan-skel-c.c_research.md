# Research: sources/bison/src/scan-skel-c.c

Purpose
- Provides the compilation wrapper for the generated skeleton scanner implementation at `src/scan-skel.c`.

Important APIs/Data Structures
- Includes `config.h`, `system.h`, and `src/scan-skel.c`.
- Contains no independent API beyond what the included generated source exports.

Control Flow
- No local control flow; runtime behavior is defined by the generated scanner.

Dependencies
- Requires the generated scanner source and the portability helpers from `system.h`.

Integration Points
- Couples the Flex-generated skeleton scanner to the C build in the same pattern as the other `*-c.c` scanner wrappers.

Risks
- Susceptible to stale or missing generated sources and include-path mismatches.

Test/Build Signals
- Successful generation and compilation are the meaningful signals for this wrapper.
- Functional coverage belongs to tests for the scanner specification in `scan-skel.l`.
