# Research: sources/gcc/gcc/cobol/inspect.h

## Purpose
`inspect.h` defines the in-memory representation for COBOL `INSPECT` statements and declares the parser-side entry points that lower `INSPECT` tallying/replacing/converting operations into downstream code generation. It is a modeling header for a single COBOL verb family.

## Important APIs/Data Structures
- `is_active(const cbl_refer_t&)` is a small utility that treats a refer as active when `field` is non-null.
- `cbl_inspect_qual_t` models `BEFORE`/`AFTER` qualifiers, storing the `INITIAL` flag and `identifier-4` refer.
- `cbl_inspect_match_t` models one match operand, including the matched refer/literal, temporary tally storage, and optional `before`/`after` qualifiers. Its methods (`match_any`, `save_premature_tally`, `premature_tally`, `matching`, `empty`) encode parser assembly behavior.
- `cbl_inspect_replace_t` extends `cbl_inspect_match_t` with a `replacement` refer for `REPLACING`.
- `cbl_inspect_oper_t` models one bounded operation (`CHARACTERS`, `ALL`, `LEADING`, `FIRST`) and holds either `matches` or `replaces`, never both.
- `cbl_inspect_t` is a vector of `cbl_inspect_oper_t` plus an optional tally target; `cbl_inspect_opers_t` is a vector of those higher-level units.
- Entry points: `parser_inspect` and `parser_inspect_conv`.

## Control Flow
- The structures mirror the grammar nesting described in the comments: whole `INSPECT` statement -> repeated bounded operations -> repeated match/replace tuples with optional qualifiers.
- Parser code can construct incomplete objects incrementally. The `premature_tally` support specifically exists because tally information may be collected before the surrounding phrase is fully assembled.
- Runtime generation is not implemented here, but the container layout ensures downstream code can iterate first by major operation, then by bounded phrase, then by operand tuple.

## Dependencies
- Requires `cbl_refer_t` and `cbl_inspect_bound_t` from the broader COBOL front end.
- Uses standard C++ containers and utilities: `std::vector`, `std::max`, and basic copy/assignment semantics.

## Integration Points
- Consumed by parser actions and by the implementation behind `parser_inspect` / `parser_inspect_conv`.
- The comments establish the semantic contract between grammar production order and the object graph later used for code generation.
- Tightly coupled to `genutil`/generator logic indirectly through `cbl_refer_t` operands and statement lowering.

## Risks
- `cbl_inspect_oper_t::is_valid()` only checks the “matches xor replaces” invariant when called; the type system does not enforce it.
- `premature_tally()` mutates state by swapping `match` and `tally` if needed, so parser misuse could scramble operand interpretation in subtle ways.
- The design depends on null `field` pointers as inactive sentinels, which is compact but easy to misuse if partially initialized refers leak in.

## Test/Build Signals
- Rich comments outlining the three-level repetition pattern signal that grammar-shape regression tests are important for `INSPECT`.
- The structures are header-only and simple enough that compile-time breakage is more likely than link-time breakage if fields are renamed or enum values change.
- Because many constructors default to “empty” state, parser tests should cover partially assembled and fully assembled `INSPECT` phrases, not just happy-path final objects.
