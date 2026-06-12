# Research: sources/gcc/gcc/cobol/parse_util.h

## Purpose

`parse_util.h` is a parser-side intrinsic-function catalog and validator. It defines the authoritative table mapping COBOL intrinsic tokens to canonical names, runtime helper names, parameter type signatures, and return types, then provides lookup and validation helpers that grammar actions and semantic code use when building intrinsic-function calls.

## Important APIs/data structures

- `function_descrs[]`:
  - Static table of intrinsic descriptors.
  - Each entry binds a parser token, COBOL spelling, runtime helper cname, compact parameter signature string, and return-field type.
- Return-type conventions:
  - `IntOrNum` (`FldInvalid`) means “derive integer vs numeric-like return from first argument”.
  - `AnumOrNat` (`FldGroup`) means “derive encoding/representation from first argument”.
- `cname_cmp`:
  - Predicate class used to match runtime helper names.
- Lookup helpers:
  - `intrinsic_token_of(const char name[])`
  - `intrinsic_cname(int token)`
  - `intrinsic_function_name(int token)`
  - `intrinsic_parameter_count(const char cname[])`
- Validation and typing helpers:
  - `intrinsic_inconsistent_parameter(size_t n, cbl_refer_t *args)` for variadic commensurability.
  - `intrinsic_return_type(int token)`
  - `intrinsic_return_field(int token, std::vector<cbl_refer_t> args)`
  - `intrinsic_invalid_parameter(int token, const std::vector<cbl_refer_t>& args)`

## Control flow

The file’s control flow is table-driven. Parser code first resolves a token or function name against `function_descrs[]`. From there:

- `intrinsic_token_of(...)` converts COBOL intrinsic spellings into parser tokens.
- `intrinsic_return_type(...)` and `intrinsic_return_field(...)` determine what temporary field should hold the result. Fixed-type intrinsics return straightforward temp fields; `FldInvalid` and `FldGroup` branch on the first argument’s field type to preserve numeric-vs-float or encoding semantics.
- `intrinsic_invalid_parameter(...)` walks the supplied argument list against the compact signature string. It validates broad type categories rather than exact field classes, emitting parser errors for invalid combinations and returning the first failing index.
- Variadic intrinsics are handled specially. The descriptor uses `'n'`, and `intrinsic_inconsistent_parameter(...)` separately checks whether all arguments stay commensurate in numeric-vs-nonnumeric class.

The file itself does not emit parser IR; instead it supplies the decision logic used by `parse_ante.h` intrinsic-call wrappers before they invoke `parser_intrinsic_call_*`.

## Dependencies

- Depends on parser-side semantic types such as `function_descr_t`, `cbl_refer_t`, and `cbl_field_t`.
- Uses field constructors from the larger parser support layer:
  - `new_alphanumeric()`
  - `new_tempnumeric()`
  - `new_tempnumeric_float()`
- Relies on semantic predicates and diagnostics supplied elsewhere:
  - `is_numeric(...)`
  - `is_integer_literal(...)`
  - `data_category_of(...)`
  - `cbl_field_type_str(...)`
  - `keyword_str(...)`
  - `yyerror(...)`
  - `cbl_internal_error(...)`
- Uses STL algorithms over the static descriptor array.

## Integration points

- `parse.y` and parser semantic helpers consume this table to implement COBOL `FUNCTION ...` support.
- `scan.l` mirrors the same intrinsic universe in its `<function>` scanner state, so correctness depends on scanner tokens and `function_descrs[]` staying aligned.
- `parse_ante.h` intrinsic wrappers call `intrinsic_invalid_parameter(...)` and `intrinsic_cname(...)` immediately before dispatching to `parser_intrinsic_call_*`.
- Repository semantics interact indirectly: the scanner/parser decide whether an intrinsic name is legal in context, then this file handles typing and runtime binding.

## Risks

- The scanner’s intrinsic token rules and this descriptor table duplicate the intrinsic inventory. Drift between them would produce tokenization/semantic mismatches.
- Signature encoding is intentionally coarse (`A`, `I`, `N`, `X`, `n`), so subtle COBOL distinctions may be enforced elsewhere or not at all.
- `intrinsic_invalid_parameter(...)` assumes descriptor length matches actual non-variadic arity; malformed table entries can trigger assertions or internal errors.
- `intrinsic_return_field(...)` hard-codes many field-type cases with `gcc_unreachable` fallthroughs, so new field types require coordinated updates.

## Test/build signals

- Successful builds require the intrinsic token enum, `function_descr_t` layout, and helper constructors to remain consistent with this table.
- Good parser tests should cover:
  - fixed-arity and variadic intrinsics,
  - repository-gated intrinsic resolution,
  - return-type derivation for `FldInvalid` and `FldGroup`,
  - invalid numeric/string parameter combinations,
  - commensurability failures for variadic intrinsics.
- Because the file is table-heavy, regressions are likely to show up first as wrong token-to-runtime mapping or wrong temporary-field type selection rather than compile failures.
