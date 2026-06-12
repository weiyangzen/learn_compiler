# Research: sources/bison/src/symtab.h

Purpose
- Declares the public symbol-table model for Bison, including symbol classes, declaration status, semantic-type tracking, precedence relations, code properties, and the lookup/update APIs used across grammar processing.

Important APIs/Data Structures
- Defines `symbol_class`, `symbol_number`, `declaration_status`, `code_props_type`, `struct symbol`, and `struct sym_content`.
- Declares symbol and semantic-type lookup/creation functions, metadata setters, code-property accessors, pack/check lifecycle functions, precedence registration helpers, and warnings.
- Exposes special built-in symbols and the `tag_seen` flag.

Control Flow
- The API is staged around grammar reading: create or fetch symbols, assign class/type/code/precedence metadata, validate definitions, then pack to final numbering.
- The header also exposes the precedence/associativity graph registration functions used after symbol creation.

Dependencies
- Depends on `assoc.h`, `location.h`, `scan-code.h`, and `uniqstr.h`.
- The exposed structs embed code-prop arrays and locations directly, which couples the header to scanner and diagnostic types.

Integration Points
- This is the core contract for grammar scanning, rule construction, semantic-action translation, precedence handling, and parser-table generation.
- The explicit built-in symbol exports let unrelated modules reason about `$accept`, `$end`, `error`, and `$undefined` consistently.

Risks
- Publicly exposing mutable structs and globals makes it easy for downstream code to bypass intended validation paths.
- Several semantics are encoded by convention, such as `NUMBER_UNDEFINED` and status transitions from `undeclared` to `used` to `needed` to `declared`.

Test/Build Signals
- Because so many modules include this header, type drift or signature changes surface quickly at build time.
- Interface-level tests should ensure the documented lifecycle around definition checking and symbol packing remains valid.
