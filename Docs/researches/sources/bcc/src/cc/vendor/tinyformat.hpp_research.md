# Research: sources/bcc/src/cc/vendor/tinyformat.hpp

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/cc/vendor/tinyformat.hpp`
- Purpose: bundled type-safe `printf`-style formatting library using iostreams.
- Important symbols: `tfm::format`, `printf`, `printfln`, `FormatList`, `FormatArg`, and large macro set for pre-variadic-template compatibility.
- Dependencies/config: header-only; optionally uses variadic templates, otherwise macro-generated overloads.
- Integration role: lightweight formatting backend used in USDT code generation and messaging.
- Risks/study notes: printf compatibility is partial; unsupported conversions intentionally assert. Header is large and macro-heavy but self-contained.
