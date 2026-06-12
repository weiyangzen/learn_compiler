# Research: sources/gcc/gcc/go/gofrontend/embed.cc

## Purpose
`embed.cc` implements frontend support for `go:embed`. It reads files and embed configuration JSON, validates the configured pattern-to-file mapping, and synthesizes frontend initializer expressions for `string`, `[]byte`, and `embed.FS` targets.

## Important APIs/data structures
- `Gogo::read_file` is the shared file loader used both for embed configuration and embedded payload contents.
- `Json_value` is a minimal owned JSON tree supporting only strings, arrays of strings, and string-keyed maps.
- `Embedcfg_reader` is a hand-written JSON parser specialized to the accepted embedcfg subset, with cursor state `p_`/`pend_`.
- `Gogo::read_embedcfg` validates top-level `Patterns` and `Files` objects and populates `embed_patterns_` and `embed_files_`.
- `Embedfs_sort` implements the path ordering required for `embed.FS`, comparing directory components before basename components.
- `Gogo::initializer_for_embeds` is the main lowering routine. It decides whether the target is string, byte slice, or `embed.FS`, resolves configured files, reads data, and builds frontend `Expression` trees.

## Control flow
- `read_embedcfg` creates an `Embedcfg_reader`, loads the file through `read_file`, parses one JSON object, checks EOF, then extracts `Patterns` and `Files`.
- Parsing is recursive but intentionally narrow: `read_value` dispatches to string/object/array, `read_object` and `read_array` enforce commas and closing tokens, and `read_string` handles the supported escape forms including `\uXXXX`.
- `initializer_for_embeds` first rejects missing embed configuration, then classifies the destination type into one of three embed modes.
- It resolves each pattern in the source directives through `embed_patterns_`, checks that every configured logical path appears in `embed_files_`, de-duplicates paths, and for `embed.FS` also injects needed directory entries with trailing slashes.
- For `string` and `[]byte`, exactly one path must remain; the file is loaded and returned as a string literal or cast byte-slice literal.
- For `embed.FS`, the collected paths are sorted, validated against the expected internal struct layout, and converted into nested composite literals representing file records, the backing slice, a heap allocation of that slice, and finally the outer `embed.FS` struct.

## Dependencies
- Uses POSIX file APIs (`open`, `fstat`, `read`, `close`) and `stat` metadata.
- Depends on `go-diagnostics.h` for all user-visible errors.
- Depends on `lex.h` only for `Lex::append_char`, which converts parsed Unicode escapes into UTF-8 appended to `std::string`.
- Depends on `types.h`, `expressions.h`, and `gogo.h` to inspect destination types and construct initializer expressions.
- Uses `operator.h` only transitively through the frontend expression/type ecosystem.

## Integration points
- Build systems feed this code through `-fgo-embedcfg`; the frontend itself does not discover files on disk by pattern matching.
- `embed_patterns_` and `embed_files_` are stored on `Gogo`, so other frontend phases can request the synthesized initializer later when lowering variable declarations.
- The generated values are pure frontend expressions, which means normal constant/composite literal lowering and backend emission handle the final object representation.
- Internal layout checks for `embed.FS` couple this code to the exact frontend type shape of the `embed` package's file-system representation.

## Risks
- The JSON reader is deliberately incomplete. Numbers, booleans, nulls, and arrays of non-strings are rejected; config producers must stay within this subset.
- `read_file` rejects files larger than 2,000,000,000 bytes, which is prudent for object-size control but can surprise very large embed payloads.
- `initializer_for_embeds` assumes the `embed.FS` internal struct has one pointer field whose pointed-to slice element struct contains `.embed.name` and `.embed.data`; frontend or library layout changes will break embedding with internal-error diagnostics.
- The `embed.file` hash field is intentionally left `NULL` with a `FIXME`, so any future consumer of that hash must update this code.
- Error handling is mostly fail-fast per initializer/config load. Partial mappings can leave some patterns embedded and others rejected depending on call sequence.

## Test/build signals
- Compile-time signal comes from tight coupling to `Type` queries and `Expression::make_*` constructors; layout drift will break builds or trigger internal-error diagnostics.
- Runtime signal comes from user-facing diagnostics on malformed config, unmapped patterns/files, invalid destination types, multiple files for scalar targets, and I/O failures.
- Successful `go:embed` compilation exercises both parser paths and initializer synthesis, while `embed.FS` cases specifically validate sort order and struct-shape assumptions.
