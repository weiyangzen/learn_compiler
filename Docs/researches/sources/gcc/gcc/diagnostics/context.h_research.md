# Research: sources/gcc/gcc/diagnostics/context.h

## Purpose
Declares the main diagnostics state object and the lightweight policy helpers used to print source locations and source excerpts. This header defines most of the diagnostics subsystem’s public internal surface.

## Important APIs/Data Structures
Major types are `column_policy`, `location_print_policy`, `html_label_writer`, `source_print_policy`, and `diagnostics::context`. `context` exposes initialization, sink management, grouping, reporting, buffering, fix-it setup, URLifier/client metadata management, option queries, and many configuration setters. The data members show the full state model: printer, file cache, counters, option classifier, sinks, grouping state, diagram theme, fix-it change set, buffer, and logger.

## Control Flow
Callers configure a context, then report diagnostics through group-aware APIs or lower-level `diagnostic_impl`. Policy helper objects snapshot context settings so source printing can be decoupled from the mutable context during formatting. Output routing then happens through registered sinks.

## Dependencies
Pulls in `lazily-created.h`, `unique-argv.h`, option classifier/manager types, context/source/column options, counters, logging, and forward declarations for many diagnostics subsystems.

## Integration Points
Every frontend or sink that participates in diagnostics touches this header. It is also the contract surface for buffer management, SARIF/logical-location metadata, diagram emission, and fix-it accumulation.

## Risks
The header exposes many raw-pointer-owned members because the class lacks a normal constructor/destructor model. That makes lifetime discipline and call ordering critical. The comments explicitly warn against adding more responsibilities, which is a sign the type is already near “god object” territory.

## Test/Build Signals
No tests in the header itself, but its APIs are exercised by `context.cc` selftests and by nearly all diagnostics integration tests. The detailed comments are useful because they document ownership and layering assumptions not enforced by the type system.
