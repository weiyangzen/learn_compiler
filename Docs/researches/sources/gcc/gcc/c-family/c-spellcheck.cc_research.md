# Research: sources/gcc/gcc/c-family/c-spellcheck.cc

## Purpose

`c-spellcheck.cc` adds C-family-specific spellchecking support for macro names. It filters the libcpp identifier table to candidates that are sensible to suggest, excluding reserved implementation names in most cases, and feeds the remaining macros into the generic edit-distance matcher.

## Important APIs and Data Structures

- `name_reserved_for_implementation_p(const char *)`: small policy helper that identifies names beginning with `_` followed by `_` or an uppercase letter.
- `should_suggest_as_macro_p(cpp_hashnode *)`: filters identifier-table entries down to macros that should appear in suggestions.
- `find_closest_macro_cpp_cb(...)`: callback for `cpp_forall_identifiers` that forwards surviving candidates into a `best_macro_match`.
- `best_macro_match::best_macro_match(...)`: constructor implementation that walks all identifiers in the current preprocessor state and calls `consider` on each candidate.
- Selftest entry point `selftest::c_spellcheck_cc_tests()`.

## Control Flow

1. Callers construct `best_macro_match` with a goal identifier, a current best distance, and a `cpp_reader`.
2. The constructor invokes `cpp_forall_identifiers`, which visits every `cpp_hashnode` known to libcpp.
3. `find_closest_macro_cpp_cb` ignores non-macros and macros filtered out by `should_suggest_as_macro_p`.
4. Remaining candidates are passed to `best_match<tree, cpp_hashnode *>::consider`, which handles edit-distance ranking in the generic spellcheck layer.
5. Under `CHECKING_P`, the file’s selftest validates only the reserved-name predicate.

## Dependencies

- Libcpp identifier and macro APIs from `cpplib.h`.
- Generic tree spellchecking support from `spellcheck-tree.h` and the template declarations in `c-spellcheck.h`.
- GCC selftest framework from `selftest.h`.

## Integration Points

- Extends the shared spellcheck framework with macro-specific candidate collection rather than implementing edit distance itself.
- Relies on libcpp’s current identifier table, so suggestions reflect macros visible in the current preprocessing context.
- Shares policy with diagnostics that want to avoid suggesting reserved implementation names while still allowing builtin macros such as `__FILE__` and `__LINE__`.

## Risks

- The reserved-name heuristic is intentionally narrow and syntax-based; it may exclude some macros that a user would expect to see or retain implementation names that are safe in diagnostics but noisy.
- Suggestion quality depends on the size and contents of libcpp’s identifier table, so performance and ranking can vary with preprocessing state.
- The constructor performs a full identifier-table traversal every time a `best_macro_match` is built.

## Test/Build Signals

- Local selftests exist under `CHECKING_P`: `test_name_reserved_for_implementation_p` and `c_spellcheck_cc_tests`.
- There are no file-local fatal errors; validation is mostly indirect through diagnostic suggestion quality and selftest success.
