# Research: sources/gcc/gcc/read-rtl.cc

## Purpose

This file is GCC’s generic RTL reader. It parses textual RTL expressions, machine-description iterator constructs, attributes, vectors, strings, flags, and reuse syntax, producing `rtx` objects either for generator programs (`GENERATOR_FILE`) or for compiler/runtime consumers such as the function-dump reader.

## Important APIs/Data Structures

- Core mapping types:
  - `map_value` stores `(number, string)` pairs
  - `mapping` associates iterator/attribute names with linked `map_value` lists
  - `iterator_group` packages the attribute/iterator tables plus group-specific callbacks for modes, codes, ints, and substitution iterators
  - `iterator_use` and `attribute_use` defer iterator/attribute application until a full expansion pass
- Global parser state:
  - `rtx_reader *rtx_reader_ptr`
  - iterator groups `modes`, `codes`, `ints`, `substs`
  - vectors `current_iterators`, `iterator_uses`, `attribute_uses`
- `md_reader` helpers implemented here:
  - `apply_iterator_to_string`
  - `copy_rtx_for_iterators`
  - `record_potential_iterator_use`
  - generator-only `read_conditions`, `read_mapping`, and overloaded-name support
- `rtx_reader` methods implemented here:
  - `read_rtx`
  - `read_until`
  - `rtx_alloc_for_name`
  - `read_rtx_code`
  - `read_rtx_operand`
  - `read_nested_rtx`
  - `read_rtx_variadic`
  - constructor/destructor
- Generator-only iterator/substitution machinery:
  - `apply_iterators`
  - `apply_attribute_uses`
  - `read_subst_mapping`
  - `check_code_iterator`
  - `check_attribute_codes`
  - overloaded-name tracking for `@`-prefixed patterns

## Control Flow

1. `rtx_reader` construction sets the global singleton and performs one-time iterator-table initialization.
2. `read_rtx` receives a directive name. In generator builds it first handles declarations such as `define_mode_iterator`, `define_code_attr`, `define_subst_attr`, and `define_conditions`; otherwise it parses a concrete RTL expression.
3. `read_rtx_code` allocates an `rtx`, handles special forms like `reuse_rtx` and `const_double_zero`, parses flags and modes, reads insn UIDs when relevant, then delegates each operand to `read_rtx_operand`.
4. `read_rtx_operand` interprets operand formats from `GET_RTX_FORMAT`, recursively reading nested RTL, vectors, strings/templates, integers, locations, and registers.
5. After normal operands are read, subclasses may consume extra trailing syntax via `handle_any_trailing_information`; then `CONST_WIDE_INT` payloads and variadic `AND`/`IOR` sugar are handled.
6. In generator builds, iterator/attribute uses are recorded during parsing rather than applied immediately. `apply_iterators` then enumerates every iterator-value combination, applies attributes and conditions, copies the RTL, and pushes expanded variants into the output queue.
7. String fields can independently undergo `<attr>` substitution through `apply_iterator_to_string`, allowing the same iterator system to affect pattern names, templates, and conditions.

## Dependencies

- Depends on GCC RTL core definitions from `rtl.h`, plus machine/target constants from `tm.h`.
- Reuses generic machine-description parsing support from `read-md.h`.
- Uses obstacks for temporary vector/string construction and `gensupport.h` for generator-side support structures such as overloaded names.
- Compiles in two modes:
  - generator mode for MD expansion logic
  - compiler mode for runtime RTL parsing and reuse handling

## Integration Points

- Serves as the base parser used by higher-level readers such as `function_reader` in `read-rtl-function.cc`.
- Under `GENERATOR_FILE`, it is part of the machine-description pipeline that expands iterators, attributes, substitutions, and overloaded pattern families before instruction generation.
- In compiler builds, it supports direct parsing of compact/full RTL syntax, including reuse IDs and wide integers, for tools and testing infrastructure.
- The virtual methods `read_rtx_operand`, `handle_any_trailing_information`, `postprocess`, and `finalize_string` make it a reusable parsing substrate rather than a single fixed front end.

## Risks

- Iterator expansion relies on global mutable state (`rtx_reader_ptr`, iterator vectors, current values), so reentrancy and concurrency assumptions are weak.
- Generator-only attribute resolution can be ambiguous across iterator groups, and the code explicitly diagnoses conflicting matches; new iterator schemes could easily trigger latent ambiguity.
- The parser accepts many syntax variants and special cases (`reuse_rtx`, compact insn names, repeated vectors, braced templates), which increases compatibility but also raises maintenance cost when dump/MD syntax evolves.
- Correctness depends on `GET_RTX_FORMAT` compatibility across codes; mixed-format code iterators and attributes are rejected because downstream parsing would otherwise misinterpret operands.

## Test/Build Signals

- Strong compile-time signal comes from the dual-build design: the file must compile in both generator and compiler configurations.
- The parser contains many `fatal_with_file_and_line`, `fatal_expected_char`, `gcc_assert`, and format-validation checks that fail fast on malformed MD/RTL input.
- Successful use by `read-rtl-function.cc` is an indirect integration signal that the generic parser still supports function-dump syntax extensions.
