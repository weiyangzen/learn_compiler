# Research: sources/gcc/gcc/rust/parse/rust-parse.cc

## Purpose
This `.cc` file contains non-template parser support routines that do not live in the large template implementation header. In the listed sources, its two main responsibilities are module path extraction from `#[path = ...]` attributes and macro matcher follow-set compatibility checks.

## Important APIs/Data Structures
- `extract_module_path(const AST::AttrVec &inner_attrs, const AST::AttrVec &outer_attrs, const std::string &name)`: resolves a module file path override from attributes or falls back to the provided module name/path.
- Internal helpers:
  - `contains(std::vector<T>&, T)`
  - `get_back_ptr(const std::vector<std::unique_ptr<T>>& )`
  - `get_front_ptr(const std::vector<std::unique_ptr<T>>& )`
- Macro matcher validation:
  - `peculiar_fragment_match_compatible_fragment(...)`
  - `peculiar_fragment_match_compatible(...)`
  - `is_match_compatible(const AST::MacroMatch &last_match, const AST::MacroMatch &match)`
- Important data structures involved:
  - `AST::AttrVec`, `AST::Attribute`
  - `AST::MacroMatch`, `AST::MacroMatchFragment`, `AST::MacroMatchRepetition`, `AST::MacroMatcher`
  - `AST::MacroFragSpec::Kind`
  - follow-set tables stored as `std::unordered_map<..., std::vector<...>>`

## Control Flow
`extract_module_path()` scans inner attributes first, then outer attributes, looking for the `path` attribute name from `Values::Attributes::PATH`. If it finds a path attribute without input, or with only whitespace after the `=`, it emits a diagnostic and falls back to the original module name. Otherwise it strips leading `=` and whitespace, normalizes path separators on DOS-like filesystems, and returns the resulting path string.

The macro compatibility logic is table-driven and recursive. `peculiar_fragment_match_compatible_fragment()` checks a fragment-followed-by-fragment case against a restricted map for `path`, `ty`, and `vis` fragment kinds. `peculiar_fragment_match_compatible()` handles a previous fragment followed by a token, repetition, matcher, or fragment, deriving the effective first token when needed and emitting targeted diagnostics plus an “allowed tokens are ...” note on failure.

`is_match_compatible()` is the public recursive helper in this file. It peels nested repetitions until it reaches the effective trailing match component, short-circuits on token and matcher cases, and applies the fragment-follow-set logic only when the terminal fragment kind advertises restrictions.

## Dependencies
- Includes `rust-parse.h`, `rust-linemap.h`, `rust-diagnostics.h`, `rust-token.h`, and `rust-attribute-values.h`.
- The module-path routine integrates with attribute representations and diagnostics.
- The matcher routines depend on token descriptions, fragment-spec query APIs, and macro-match AST polymorphism.
- Among the listed files, `extract_module_path()` is directly used by `parse_module()` in `rust-parse-impl.hxx`.

## Integration Points
This file acts as a bridge for logic that is parser-related but not naturally embedded in every parser template instantiation. `extract_module_path()` directly influences inline-module resolution for `mod name { ... }` parsing when `#[path]` attributes are present. `is_match_compatible()` and its helper routines support declarative macro parsing by checking matcher follow-set legality, complementing the macro-definition parsers in `rust-parse-impl.hxx`.

## Risks
- `extract_module_path()` trusts attribute input to be string-shaped text after `=` but performs only limited normalization in this file.
- The helper `contains(std::vector<T>&, T)` takes a non-const vector reference even though it only reads, which is harmless here but unnecessarily restrictive.
- The follow-set tables are hand-maintained and partial by design; if Rust macro fragment rules evolve, these tables can become inaccurate.
- `is_match_compatible()` uses recursion over nested repetitions. The file itself questions whether expansion depth matters, so deeply nested matcher structures may be a maintenance concern.

## Test/Build Signals
No tests or build recipe live in this file. The visible signals are behavioral:
- platform-conditional path separator rewriting under `HAVE_DOS_BASED_FILE_SYSTEM`
- diagnostics emitted through `rust_error_at()` and `rust_inform()`
- dependence on exact token and fragment follow sets for macro matcher legality
- direct consumption by `parse_module()` in the main parser implementation, making module loading and declarative macro parsing the most obvious regression surfaces
