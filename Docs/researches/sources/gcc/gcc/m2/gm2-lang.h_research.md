# Research: sources/gcc/gcc/m2/gm2-lang.h

## Purpose
Declares the frontend-visible GNU Modula-2 language-hook helpers shared across GCC frontend source files.

## Important APIs/Data Structures
- Direct headers: config.h, system.h, ansidecl.h, coretypes.h, opts.h, tree.h

## Control Flow
This header is declaration-only. Callers import it to reach gimplification, type-size, option, and genericization helpers implemented in `gm2-lang.cc`.

## Dependencies
Direct textual dependencies come from: config.h, system.h, ansidecl.h, coretypes.h, opts.h, tree.h, gimple.h.

## Integration Points
The file is part of the GCC frontend side of GNU Modula-2 and integrates with GCC trees, gimple, diagnostics, option decoding, and garbage-collected GTY metadata. Other frontend passes consume these entry points while constructing trees, gimple, diagnostics, and parser/runtime metadata.

## Risks
The main risk is ABI drift across translation units. Changes to declarations, macros, or assumed ownership conventions can break callers without any local implementation change in this header.

## Test/Build Signals
Build signals come from successful integration into the GCC frontend: the files include GCC internal headers, use GTY/GC-managed containers or `lang_hooks`, and therefore must compile inside the full GCC build. No standalone tests are visible in the file, so confidence comes from frontend compilation and regression suites that exercise parsing, lowering, and diagnostics.
