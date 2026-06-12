# Research: sources/gcc/gcc/m2/gm2-gcc/m2type.h

## Purpose
Declares the GNU Modula-2 type-construction and range-checking interface used while lowering Modula-2 declarations and expressions onto GCC tree nodes.

## Important APIs/Data Structures
- Type aliases/macros: typedef void *m2type_Constructor;, #define m2type_h, #define EXTERN extern "C"
- Direct headers: stdbool.h

## Control Flow
This header is declaration-only. It groups the frontend type API into range predicates, array/record/set/enum constructor helpers, built-in type accessors, function-type builders, and low-level type-conversion utilities. Actual control flow lives in the corresponding implementation and its callers.

## Dependencies
Direct textual dependencies come from: stdbool.h.

## Integration Points
The file is part of the GCC frontend side of GNU Modula-2 and integrates with GCC trees, gimple, diagnostics, option decoding, and garbage-collected GTY metadata. Other frontend passes consume these entry points while constructing trees, gimple, diagnostics, and parser/runtime metadata.

## Risks
The main risk is ABI drift across translation units. Changes to declarations, macros, or assumed ownership conventions can break callers without any local implementation change in this header.

## Test/Build Signals
Build signals come from successful integration into the GCC frontend: the files include GCC internal headers, use GTY/GC-managed containers or `lang_hooks`, and therefore must compile inside the full GCC build. No standalone tests are visible in the file, so confidence comes from frontend compilation and regression suites that exercise parsing, lowering, and diagnostics.
