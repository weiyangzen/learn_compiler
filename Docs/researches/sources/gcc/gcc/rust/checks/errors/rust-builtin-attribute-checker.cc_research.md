# Research: sources/gcc/gcc/rust/checks/errors/rust-builtin-attribute-checker.cc

## Purpose
This file validates builtin Rust attributes: whether they are allowed on a given item kind and whether their inputs have the expected shape and crate-context constraints.

## Important APIs/Data Structures
- `check_inner_attribute(...)` rejects builtin attributes that cannot appear at crate level.
- Handler namespace functions validate specific attributes such as `doc`, `deprecated`, `link_section`, `export_name`, `link_name`, `proc_macro*`, `target_feature`, and `no_mangle`.
- `attribute_checking_handlers` maps attribute names to handler functions.
- `check_valid_attribute_for_item(...)` enforces item-kind compatibility for attributes like `target_feature`, `cold`, `inline`, and `repr`.
- `BuiltinAttributeChecker` drives traversal with `default_outer_attribute_check(...)`.

## Control Flow
- Crate visitation first checks inner attributes.
- Each visited attribute dispatches through `lookup_handler`, if any.
- Item visitors check outer-attribute applicability; functions add extra checks such as requiring `unsafe` for `#[target_feature]` and ASCII-only names for `#[no_mangle]`.
- Handler functions inspect attribute input forms and emit precise diagnostics or usage hints.

## Dependencies
- Depends on builtin attribute lookup tables, attribute value constants, diagnostics, session options, and utility helpers like `is_ascii_only`.

## Integration Points
- Complements the generic `AttributeChecker`; this file is specifically for builtin attributes with known semantics.
- Consumed early enough that malformed builtin attributes are rejected before downstream passes rely on them.

## Risks
- Several handlers are intentionally shallow or FIXME-marked, especially around richer `doc(...)` forms.
- The checker depends on string-name dispatch, so table drift between builtin definitions and handlers can create silent coverage gaps.
- `default_outer_attribute_check` copies item arguments by value in template usage style, which is acceptable here but easy to overlook if item classes become heavier.

## Test/Build Signals
- Diagnostics include explicit usage forms and Rust error code `E0754` for malformed `no_mangle`.
- Builtin attribute regression tests should cover both handler validation and item-kind restrictions.
