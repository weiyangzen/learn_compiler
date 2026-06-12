# Research: sources/gcc/libcpp/location-example.txt

## Purpose

`location-example.txt` is not executable code; it is an explanatory artifact showing how libcpp's internal location machinery is expected to present ordinary maps, macro maps, and source coordinates when GCC is run with the undocumented `-fdump-internal-locations` option. It functions as living documentation for `line-map.cc` behavior, especially the shape of location intervals and the distinction between expansion and definition provenance for macro tokens.

## Important APIs And Data Structures

- Demonstrated external signal: `-fdump-internal-locations`
  The text describes stderr output rather than implementing the option itself.
- Demonstrated concepts from `line-map.cc`
  `location_t` intervals, reserved locations, ordinary maps, macro maps, `included_from`, `start_location`, per-line bases, line/column encoding, macro token x/y locations, and expansion points.
- Demonstrated source setup
  A small `test.c` / `test.h` example with `#include "test.h"` and `#define PLUS(A, B) A + B`, then two macro invocations.

## Control Flow

The document walks through a compile of `test.c`, then presents the dump in the order the line-map subsystem creates and later reports data. It starts with reserved locations, then ordinary maps for the main file, built-in and command-line synthetic sources, the system predefines header, a renamed `test.c`, the entered include file `test.h`, and the post-include continuation map for `test.c`.

After describing the ordinary-map intervals, it shows the unallocated gap and then the macro-map region near the top of the `location_t` space. For each `PLUS` expansion, the dump records the macro interval, the expansion point in `test.c`, and per-token x/y pairs. In this presentation, x-locations represent the token in the caller context while y-locations represent the token in the macro definition context; tokens not tied to argument substitution show `0, 0`.

## Dependencies

- Conceptual dependency on `line-map.cc`
  The formatting and fields shown correspond to `linemap_dump`, `line_table_dump`, `linemap_dump_location`, macro-location encoding, and include ancestry created there.
- Conceptual dependency on `macro.cc`
  The macro intervals and token-location pairs only exist because macro expansion allocates macro maps and records token provenance.
- Conceptual dependency on GCC preprocessing startup
  Synthetic sources such as `<built-in>`, `<command-line>`, and `/usr/include/stdc-predef.h` reflect wider GCC/libcpp startup behavior.

## Integration Points

- Serves as a concrete example for developers reading or debugging `line-map.cc`.
- Provides a reference for interpreting dumps during failures in macro diagnostics, include-stack handling, or location comparisons.
- Bridges ordinary and macro map semantics for anyone instrumenting macro expansion in `macro.cc`.

## Risks

- Because this is static documentation rather than a generated golden test, it can drift from current behavior if the dump format or map-allocation policy changes.
- It uses environment-specific paths and startup headers such as `/usr/include/stdc-predef.h`; exact numbers and file names may vary across platforms or configurations.
- The file explains internal fields like x/y token locations informally, so readers still need source code to understand precise semantics.

## Test/Build Signals

- The document itself is a test/build signal: it names the diagnostic switch and shows the expected class of output when location dumping is working.
- Presence of both ordinary-map and macro-map sections indicates that a healthy build should preserve macro-tracking support, include ancestry, and monotonic location-space partitioning.
- The repeated `PLUS` expansions show that separate invocations should allocate distinct macro intervals with consistent token provenance, which is useful when comparing actual dump output to intended behavior.
