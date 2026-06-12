# Research: sources/bison/data/skeletons/variant.hh

## Purpose
`variant.hh` is the C++ semantic-value support skeleton for `api.value.type=variant`. It does not use `std::variant`; instead it emits a custom raw-storage `value_type` plus helper macros and constructors so generated C++ parsers can store typed semantic values while the parser state itself tracks which type is active.

## Important APIs/Data Structures
- `b4_value_type_declare` emits class `value_type`, the central raw-storage container used in generated parsers.
- `value_type` supports `emplace`, `build`, `as`, `swap`, `move`, `copy`, and `destroy`, plus optional `typeid`-based assertions in parse-assert builds.
- `b4_symbol_variant` dispatches build/copy/move/destroy actions by symbol kind through a generated `switch`.
- `b4_symbol_value` and `b4_symbol_value_template` override semantic-value extraction for variant-based parsers.
- `b4_variant_includes` adds the assertion/typeinfo includes needed for checked builds.
- Token-constructor helpers include `_b4_token_maker_define`, `_b4_symbol_constructor_define`, `b4_basic_symbol_constructor_define`, and `b4_token_constructor_define`.
- Size/alignment helpers such as `b4_char_sizeof` and the generated `union_type` compute the maximum storage needed across all declared semantic types.

## Control Flow
- The file first defines helper macros for variant dispatch and raw-storage sizing.
- `b4_value_type_declare` then emits the custom `value_type` class with manual lifetime management and no implicit knowledge of the active type beyond optional debug assertions.
- It overrides `b4_symbol_value` accessors so later skeleton code retrieves typed values via `value_type::as<T>()`.
- The second half of the file emits token/symbol constructor helpers, including grouped token-range assertions and `make_TOKEN(...)` factories used by token-constructor-enabled parsers.

## Dependencies
- Consumed by C++ parser skeletons such as `lalr1.cc` and `glr2.cc` when variant semantic values are enabled.
- Relies on surrounding Bison metadata: symbol kinds, per-symbol semantic types, token visibility, location support, parse-assert toggles, and C++ version checks.
- Uses standard C++ facilities such as placement new, `typeid`, `std::swap`, `std::move`, `std::forward`, and raw aligned storage via a union buffer.

## Integration Points
- `lalr1.cc` and `glr2.cc` include this skeleton conditionally and then route symbol construction, default actions, copying, moving, and destruction through the macros defined here.
- Generated token constructors (`make_FOO`) become part of the parser's public token-construction API when enabled.
- Parser debug/printer/destructor code depends on `b4_symbol_variant` and `b4_symbol_value_template` to interact with stored semantic values safely.

## Risks
- The implementation is a manual tagged-storage scheme without automatic type tracking in release builds; misuse can produce undefined behavior rather than clean type errors.
- Storage sizing is generated from all semantic types. If that metadata or alignment assumptions drift, the buffer can become insufficient or incorrectly aligned.
- Many parser paths rely on matched `emplace`/`copy`/`move`/`destroy` sequences. Any mismatch introduces leaks, double-destruction, or stale type assertions.
- Constructor-generation macros are dense and token-type-sensitive, so small macro bugs can surface as template or overload-resolution failures in generated parsers.

## Test/Build Signals
- C++ parser generation with `api.value.type=variant` is the primary signal; non-variant parsers do not exercise this file.
- Strong coverage should include token constructors, locations on/off, parse assertions on/off, C++03 compatibility paths, and user `%printer`/`%destructor` logic.
- Compile-time template errors or runtime assertion failures around `value_type::as<T>()`, `destroy<T>()`, or `make_TOKEN(...)` are strong indicators of regressions here.
