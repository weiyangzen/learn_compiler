# Research: sources/bison/src/location.h

## Purpose
This header defines the source-position and source-range types used throughout Bison diagnostics and grammar metadata. It establishes a consistent representation for file/line/column/byte boundaries and the helper APIs that compute, compare, print, and render locations.

## Important APIs/Data Structures
`boundary` stores `file`, `line`, `column`, and `byte`. `location` stores `start` and `end` boundaries. Inline helpers include `boundary_set`, `boundary_cmp`, `equal_boundaries`, and `location_cmp`. Exported APIs include `location_compute`, `location_print`, caret lifecycle/rendering helpers, `location_empty`, and `boundary_set_from_string`. `GRAM_LTYPE` aliases `location` for parser use.

## Control Flow
Most logic here is in inline comparison/setup helpers rather than runtime algorithms. The operational contract is that scanners advance a `boundary`, derive `location` ranges from it, and consumers later print or highlight those ranges.

## Dependencies
The header depends on standard boolean/stdio/string headers plus `uniqstr.h` for interned file names.

## Integration Points
Nearly every subsystem carrying source-origin metadata uses this header: grammar rules, named references, `%define` storage, scanner diagnostics, and fix-it output. `muscle-tab.c` relies on the serialized boundary format described in the comments.

## Risks
Line, column, and byte semantics are intentionally distinct, and callers must not conflate them. The header permits nonpositive values to mean "unknown/not displayed", which is useful but easy to mishandle in formatting code. Because file names are interned `uniqstr` values, pointer equality assumptions may leak into callers.

## Test/Build Signals
`local.mk` lists this header in the shipped source set. Correctness is exercised indirectly by every parser error, warning, fix-it, and `%define` location lookup that crosses these types.
