# Research: sources/gcc/gcc/c-family/c-spellcheck.h

## Purpose

`c-spellcheck.h` is the C-family macro spellchecking interface layer. It declares the reserved-name predicate, adapts libcpp macro identifiers to the generic edit-distance framework, and declares the concrete matcher used to search for likely macro-name corrections.

## Important APIs and Data Structures

- `name_reserved_for_implementation_p(const char *str)`: exported helper implemented in `c-spellcheck.cc`.
- `template <> struct edit_distance_traits<cpp_hashnode *>`: specialization that tells the generic spellchecker how to measure length and extract character data from a libcpp macro identifier.
- `class best_macro_match : public best_match<tree, cpp_hashnode *>`: typed wrapper over the generic `best_match` template for macro suggestions.

## Control Flow

- The header mainly provides compile-time adaptation rather than runtime logic.
- Generic spellcheck code can instantiate `edit_distance_traits<cpp_hashnode *>` to obtain the macro name length and string bytes from `hashnode->ident`.
- Callers construct `best_macro_match`, whose implementation in `c-spellcheck.cc` performs the actual identifier-table scan.

## Dependencies

- Depends on the generic spellchecking framework in `spellcheck.h`.
- Uses libcpp’s `cpp_hashnode` layout and GCC `tree` as template arguments, so includers must already be in GCC internal context.

## Integration Points

- Bridges libcpp macro identifiers into the generic edit-distance engine without duplicating the algorithm.
- Provides the typed interface that diagnostics or parser recovery code can use when they want “nearest macro name” suggestions.
- Paired directly with `c-spellcheck.cc`, which supplies the constructor behavior and selftests.

## Risks

- The specialization assumes `cpp_hashnode->ident.len` and `ident.str` remain the canonical macro spelling representation.
- Because this is a template customization, ODR-like inconsistencies or missing includes would surface as compile-time issues rather than runtime failures.
- The interface is tightly coupled to libcpp internals; any structural change to `cpp_hashnode` would require synchronized updates here.

## Test/Build Signals

- The header has no selftests itself.
- Its main validation path is successful compilation of spellcheck users plus the runtime/selftest coverage in `c-spellcheck.cc`.
