# Research: sources/bpftrace/src/format_string.cpp

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/format_string.cpp`
- Purpose: parses bpftrace format strings, validates argument types against specifiers, and renders runtime `Primitive` values.
- Important symbols: `FormatSpec::regex` recognizes libc-style specifiers plus bpftrace extensions `r`, `rx`, `rh`, `gr`; `FormatString::parse()` splits literal fragments from specs; `check()` enforces arity/basic type compatibility; `FormatSpec::apply()` dispatches to conversion helpers.
- Dependencies: `output::Primitive`, `SizedType`/`Type`, `util::hex_format_buffer`, `util::GFPFlags`, `util/result`.
- Integration role: shared formatting engine for `printf`-style builtins and output paths that need stable specifier semantics independent of libc `printf`.
- Risks: `space_prefix` is parsed but never applied during formatting; width/precision `*` is recognized syntactically but not implemented semantically; unsupported specifiers fall back to string conversion at apply-time but are rejected earlier by `check()`.
- Study notes: symbolic values are coerced through their numeric payload for numeric/GFP formatting; runtime formatting embeds conversion failures inline as `!{error}` instead of aborting output.
