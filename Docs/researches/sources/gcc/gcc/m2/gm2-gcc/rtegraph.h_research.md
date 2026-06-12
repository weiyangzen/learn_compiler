# Research: sources/gcc/gcc/m2/gm2-gcc/rtegraph.h

## Purpose
Exposes the public entry points for building and querying the runtime-exception reachability graph from the Modula-2 frontend.

## Important APIs/Data Structures
- Extern interface: extern rtenode *rtegraph_init_rtenode (gimple *g, tree fndecl, bool is_func_call);, extern rtenode *rtegraph_lookup (gimple *g, tree fndecl, bool is_call);, extern void rtegraph_candidates_include (rtenode *n);, extern void rtegraph_allnodes_include (rtenode *n);, extern void rtegraph_externs_include (rtenode *n);, extern void rtegraph_constructors_include (rtenode *n);

## Control Flow
This header is declaration-only. It exposes the lifecycle, lookup, edge-recording, and query routines needed by other frontend passes to build the runtime-exception graph incrementally.

## Dependencies
The file has minimal direct dependencies and instead serves as a narrow ABI or declaration shim.

## Integration Points
The file is part of the GCC frontend side of GNU Modula-2 and integrates with GCC trees, gimple, diagnostics, option decoding, and garbage-collected GTY metadata. Other frontend passes consume these entry points while constructing trees, gimple, diagnostics, and parser/runtime metadata.

## Risks
The main risk is ABI drift across translation units. Changes to declarations, macros, or assumed ownership conventions can break callers without any local implementation change in this header.

## Test/Build Signals
Build signals come from successful integration into the GCC frontend: the files include GCC internal headers, use GTY/GC-managed containers or `lang_hooks`, and therefore must compile inside the full GCC build. No standalone tests are visible in the file, so confidence comes from frontend compilation and regression suites that exercise parsing, lowering, and diagnostics.
