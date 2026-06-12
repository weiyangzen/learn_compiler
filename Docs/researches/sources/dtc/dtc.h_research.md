# Research: sources/dtc/dtc.h

## Purpose
Defines the core public/internal interface for dtc compilation units: global option flags, endian helpers, property-data and marker structures, live device-tree structures, tree-construction/query APIs, validation hooks, and output/input backend entry points.

## Important APIs/Data Structures
- Global option declarations such as `quiet`, `padsize`, `phandle_format`, `generate_symbols`, and `annotate`.
- Utility helpers: `phandle_is_valid()`, `dtb_ld16/32/64()`, string predicates, and `ALIGN`.
- Property payload model: `enum markertype`, `struct marker`, and `struct data`.
- Live-tree model: `struct label`, `struct property`, `struct node`, `struct reserve_info`, and `struct dt_info`.
- Extensive construction/query API surface: property/node builders, label management, lookups by path/label/phandle, and tree/fixup generators.
- Backend/frontend entry points: `dt_from_source()`, `dt_from_blob()`, `dt_from_fs()`, `dt_to_blob()`, `dt_to_asm()`, `dt_to_source()`, `dt_to_yaml()`, `parse_checks_option()`, and `process_checks()`.

## Control Flow
- The header itself is declarative, but it sketches dtc’s full pipeline:
  parse/load into `dt_info`, run checks/fixups, then emit alternate representations.
- Iteration macros such as `for_each_property()` and `for_each_child()` define how most implementation files traverse trees.

## Dependencies
- Standard C headers, `libfdt_env.h`, `fdt.h`, and `util.h`.
- Many declarations rely on `struct srcpos`, defined elsewhere.

## Integration Points
- Shared by `dtc.c`, `checks.c`, `data.c`, lexer/parser output actions, and utility backends.
- Establishes the ownership model for markers and data values that later fixup code mutates.

## Risks
- This is a large umbrella header with many global declarations, so small changes can trigger broad rebuilds and hidden coupling.
- The API mixes public-style declarations with deeply internal structures, making abstraction boundaries weak.
- Iteration macros filter deleted entries by default, so callers must choose carefully between `withdel` and non-`withdel` variants.

## Test/Build Signals
- Compilation of nearly every listed dtc C file depends on this header.
- Breakage here would surface immediately in both make and Meson CI builds.
