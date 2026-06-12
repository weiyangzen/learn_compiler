# Research: sources/coccinelle/parsing_c/cpp_analysis_c.mli
## Purpose
Declares the macro-analysis entry point that filters grouped macro definitions down to those considered dangerous enough to require special preprocessing treatment.

## Important APIs/data structures
- Exposes `extract_dangerous_macros`.
- Input and output are both grouped as `(filename * (macro_name * define_def) list) list`, preserving per-file association.

## Control flow
- No implementation here; the interface promises a transformation from raw grouped definitions to a reduced grouped subset.

## Dependencies
- Depends on `Common.filename` and `Cpp_token_c.define_def`.

## Integration points
- Sits between macro extraction and later parse-time macro application.
- Keeps the representation compatible with grouped macro-definition inventories.

## Risks
- The name suggests selection, but callers need implementation knowledge to know that dependency closure and macro expansion can also occur.
- Grouping by file remains exposed, so duplicate macro names across files remain a concern for consumers.

## Test/build signals
- Minimal compile-time surface.
- Real verification depends on corpus-level parser behavior after feeding the selected macro set downstream.
