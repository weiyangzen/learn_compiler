# Research: sources/coccinelle/parsing_cocci/parse_printf.mli

## Purpose
`parse_printf.mli` defines the minimal public contract for parsing printf-style format substrings used during Coccinelle string-literal parsing.

## Important APIs/data structures
- `exception Not_format_string`
- `get_format_string : string -> string * string`

## Control flow
- The interface exposes a single parse attempt API:
  callers supply the text after `%`, and the implementation either returns `(recognized_format, remainder)` or raises `Not_format_string`.

## Dependencies
- The signature itself is small and only depends on OCaml built-in string types and exceptions.

## Integration points
- `parse_aux.ml` is the direct consumer; this interface keeps format parsing isolated from the broader parser helper code.

## Risks
- The very small API means all behavior is encoded implicitly in the exception and tuple contract; unsupported formats are indistinguishable unless callers handle fallback carefully.

## Test/build signals
- Any caller mismatch is caught by typechecking, but semantic correctness depends on unit tests over accepted and rejected format forms.
