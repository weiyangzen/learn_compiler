# Research: sources/gcc/gcc/go/gofrontend/go-encode-id.cc

## Purpose
- `go-encode-id.cc` implements reversible mangling helpers for Go identifiers and struct tags that must survive backend or assembler naming restrictions. It translates arbitrary source-level names into ASCII-safe symbol spellings and can also decode that mangling back to the original identifier form.

## Important APIs/Data Structures
- `go_id_needs_encoding(const std::string&)` is the fast predicate that detects non-ASCII-alphanumeric characters.
- `go_encode_id(const std::string&)` is the main mangler. It preserves plain ASCII alphanumerics, rewrites special ASCII punctuation with short underscore codes, encodes other bytes as `_xNN`, and emits `_uNNNN` or `_UNNNNNNNN` for multibyte UTF-8 runes.
- `go_decode_id(const std::string&)` performs the reverse transformation and rebuilds UTF-8 using `Lex::append_char`.
- `go_mangle_struct_tag(const std::string&)` is a smaller helper specialized for anonymous struct tag encoding inside type literal encodings.
- `Special_char_code` is the compact lookup table for common punctuation encodings such as `.` to `_0` and `/` to `_1`.

## Control Flow
- Encoding starts with identifier validation via `Lex::is_invalid_identifier`. Invalid identifiers are returned unchanged after asserting that an error has already been recorded.
- `go_encode_id` then special-cases a leading digit so no encoded symbol begins with a number, walks the input as UTF-8 via `fetch_utf8_char`, and appends either the raw character or one of the underscore escape forms.
- Decoding walks the mangled string byte by byte. Non-underscore bytes pass through, while underscore prefixes dispatch to a switch that reconstructs punctuation escapes or hexadecimal rune escapes.
- Struct-tag mangling is simpler: it scans UTF-8 and only backslash-escapes `{`, `}`, and `\` because those characters collide with the type-literal encoding syntax.

## Dependencies
- The file includes `gogo.h`, `go-location.h`, `go-linemap.h`, `go-encode-id.h`, and `lex.h`.
- It depends heavily on lexer helpers: `Lex::is_invalid_identifier`, `Lex::hex_val`, and `Lex::append_char`.
- `Linemap::predeclared_location()` is used as a synthetic location when reconstructing UTF-8 during decode.

## Integration Points
- Symbol naming and package-path encoding logic elsewhere in the frontend and backend can call `go_encode_id` before emitting assembler-visible names.
- The decode path is documented as currently unused in this frontend because the runtime carries a similar demangler for stack traces, which signals an intended contract with runtime symbol presentation.
- Struct tag mangling feeds type descriptor or type literal emission paths where raw braces would be ambiguous.

## Risks
- UTF-8 decoding in `fetch_utf8_char` assumes structurally valid input and does not validate continuation bytes. Malformed UTF-8 could therefore produce incorrect code points rather than a clean error.
- `go_decode_id` returns an empty string on several failure cases, which is simple but loses the distinction between a true decode failure and a valid empty identifier.
- The mangling scheme is tightly coupled to external expectations referenced in `names.cc` and runtime demangling behavior. Any encoding change requires coordinated updates across toolchain components.

## Test/Build Signals
- Round-trip behavior between `go_encode_id` and `go_decode_id` is the strongest runtime signal, especially for ASCII punctuation, leading digits, and multibyte Unicode identifiers.
- Build-time correctness is partly guarded by direct dependencies on lexer helpers; signature drift in `Lex` utilities would fail compilation here.
- The explicit comments about runtime demangling and currently unused decode logic indicate an area where regressions may remain latent unless dedicated tests exercise the reverse mapping.
