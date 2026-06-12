# Research: sources/dtc/dtc-parser.y

## Purpose
Defines the bison grammar for DTS source files. It builds the in-memory device tree, reserve map, properties, markers, arrays, expressions, delete directives, plugin orphan nodes, and `/incbin/` payloads.

## Important APIs/Data Structures
- Parser output globals: `parser_output` and `treesource_error`.
- Semantic value union includes names, label refs, bytes, `struct data`, properties, nodes, reserve entries, integers, and header flags.
- Grammar nonterminals build `struct dt_info`, `struct node`, `struct property`, and `struct reserve_info`.
- `is_ref_relative()` classifies relative references for plugin restrictions.
- Error-reporting macro `ERROR()` routes through `srcpos_error()`.

## Control Flow
- `sourcefile` reduces headers, memreserves, and a devicetree into `build_dt_info(...)`.
- Node/property productions create and chain tree elements, enforce property-before-subnode ordering, and attach labels.
- Property data productions merge strings, typed arrays, byte strings, references, and `/incbin/` file data.
- Integer-expression productions implement a full precedence ladder including ternary, shifts, arithmetic, bitwise, logical operators, and divide/modulo-by-zero diagnostics.
- Plugin-specific productions allow unresolved external references by building orphan nodes instead of failing immediately.

## Dependencies
- Depends on constructors and query helpers from `dtc.h`.
- Uses `srcpos.h` for precise error locations.
- Relies on lexer-provided tokens and semantic values from `dtc-lexer.l`.

## Integration Points
- Produces the `dt_info` consumed by `dtc.c`, `checks.c`, and later output backends.
- Marker creation here is what enables later phandle/path fixups in `checks.c`.
- `/incbin/` integrates file contents directly into property data via `srcfile_relative_open()` and `data_copy_file()`.

## Risks
- Grammar actions do real allocation and mutation, so parse-error recovery is intentionally shallow; malformed input can leave partially built structures.
- Plugin handling has specialized unresolved-reference semantics that must stay aligned with fixup generation later in the pipeline.
- Integer expressions are evaluated at parse time; overflow behavior is therefore tied to unsigned 64-bit C arithmetic in these actions.

## Test/Build Signals
- Generated parser source is part of `DTC_GEN_SRCS` in `Makefile.dtc`.
- Every dtc parse path and most validation logic depend on the structures assembled here.
