# Research: sources/bison/src/scan-code.h

Purpose
- Declares the data model and public API for captured grammar code fragments and for the scanner that translates Bison-specific escapes inside those fragments.

Important APIs/Data Structures
- Defines `code_props`, which records kind, code pointer, source location, usage flags, predicate status, owning rule, named reference, and optional type.
- Exposes `max_left_semantic_context` and `obstack_for_actions` as scanner-wide state used during action translation.
- Declares initializer functions for plain code, symbol actions, and rule actions, plus `code_props_translate_code`, `code_scanner_last_string_free`, `code_scanner_init`, and `code_scanner_free`.

Control Flow
- The API is staged: initialize a `code_props` instance, later call `code_props_translate_code` after grammar declarations are known, then free scanner-owned temporary storage with the scanner cleanup functions.
- The comments document strong preconditions around ownership and when embedded code becomes invalid.

Dependencies
- Depends on `location`, `named_ref`, `uniqstr`, and `struct symbol_list`.
- Encodes scanner behavior in terms of Bison-specific action contexts rather than generic string translation.

Integration Points
- Used by grammar parsing and symbol metadata handling to attach `%printer`, `%destructor`, rule actions, predicates, and symbol actions to the grammar model.
- The `is_value_used` and `max_left_semantic_context` state feed later semantic-value handling decisions in parser generation.

Risks
- Most fields are intentionally stateful and become invalid after scanner cleanup, so misuse can produce dangling pointers.
- The type intentionally exposes a struct, but comments warn that callers should not mutate fields directly; that soft encapsulation is easy to violate in C.

Test/Build Signals
- Build correctness depends on matching this header with the generated scanner implementation.
- Useful tests cover each initialization path, translation of `$` and `@` escapes, and lifetime behavior around `code_scanner_last_string_free` and `code_scanner_free`.
