# Research: sources/coccinelle/parsing_cocci/parse_printf.ml

## Purpose
`parse_printf.ml` parses the tail of C/printf-style format specifiers. It isolates `%` directive structure into parameter, flags, width, precision, length, and type components so string parsing in `parse_aux.ml` can recognize structured format fragments.

## Important APIs/data structures
- `exception Not_format_string` indicates the input does not conform to the expected printf grammar.
- Small parsing helpers:
  `check_parameter`, `check_flags`, `check_width`, `check_precision`, `check_length`, `check_type`.
- `get_all_pieces` returns the parsed tuple plus the unconsumed suffix.
- `get_format_string : string -> string * string` reconstructs the recognized format directive and returns remaining trailing text.

## Control flow
- The parser is a linear hand-written recognizer over the substring after `%`.
- Each `check_*` function consumes one optional/required segment and returns `(parsed_option, remainder)`.
- `check_type` is the terminal required step; if it fails, the whole parse fails with `Not_format_string`.
- `get_format_string` concatenates the successfully parsed optional pieces with the mandatory type and leaves any remaining suffix for the caller to handle.

## Dependencies
- Uses `Str` for a few regex-based numeric and macro checks.
- Reads `Flag.ibm` to allow IBM-specific `D(...)` format forms.
- Otherwise relies on core string operations and `Printf`.

## Integration points
- `parse_aux.ml` calls `Parse_printf.get_format_string` while decomposing string constants into `Ast0.FormatFragment` and related nodes.
- The exception boundary is intentionally simple so callers can fall back to treating a string as an opaque constant when parsing fails.

## Risks
- The parser only supports a subset noted in comments; for example PRI macros are explicitly unsupported.
- It assumes direct string indexing and uses exception-driven control flow, so malformed short strings fail abruptly.
- Support for nonstandard formats is selective (`Flag.ibm`, BSD `q`), which can leave edge-case platform formats unrecognized.

## Test/build signals
- The implementation is compact and deterministic, making table-driven unit tests over representative format strings the best signal.
- The comment documenting `%[parameter][flags][width][.precision][length]type` gives the intended grammar and should map directly to tests.
