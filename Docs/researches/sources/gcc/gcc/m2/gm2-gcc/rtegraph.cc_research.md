# Research: sources/gcc/gcc/m2/gm2-gcc/rtegraph.cc

## Purpose
Implements the runtime-exception reachability graph used to detect paths from constructors or exported procedures into exception-raising runtime calls.

## Important APIs/Data Structures
- Core data structure: `rtenode`, which stores reachability flags, the originating `gimple *`, associated `tree` function, source node, and separate vectors for normal calls and runtime calls.
- Public entry points: `rtegraph_lookup`, `rtegraph_include_function_call`, `rtegraph_include_rtscall`, `rtegraph_discover`, `rtegraph_init`, and `rtegraph_finish`.
- Diagnostic helpers: `generate_report`, `access_int`, `access_string`, and `rtenode::{error_message,warning_message,note_message}`.

## Control Flow
`rtegraph_init` allocates the global node vectors, callers populate them through `rtegraph_lookup` and the include helpers, and `rtegraph_discover` then runs a two-phase analysis: mark reachability from constructors and exported procedures, then emit diagnostics for candidate runtime-exception calls. Reachability propagates recursively through both normal call edges and runtime-call edges, while `generate_report` reconstructs source-oriented messages from the five-argument M2RTS exception-call convention.

## Dependencies
Direct textual dependencies come from: gcc-consolidation.h, ../gm2-lang.h, ../m2-tree.h, langhooks-def.h, tree-pass.h, toplev.h, debug.h, opts.h, mpfr.h, gt-m2-rtegraph.h.

## Integration Points
The file is part of the GCC frontend side of GNU Modula-2 and integrates with GCC trees, gimple, diagnostics, option decoding, and garbage-collected GTY metadata. Other frontend passes consume these entry points while constructing trees, gimple, diagnostics, and parser/runtime metadata.

## Risks
The analysis depends on callers classifying candidate/constructor/exported nodes correctly; missed edges or missed candidates silently weaken diagnostics. `generate_report` also assumes a strict five-argument runtime-exception call shape.

## Test/Build Signals
Build signals come from successful integration into the GCC frontend: the files include GCC internal headers, use GTY/GC-managed containers or `lang_hooks`, and therefore must compile inside the full GCC build. No standalone tests are visible in the file, so confidence comes from frontend compilation and regression suites that exercise parsing, lowering, and diagnostics.
