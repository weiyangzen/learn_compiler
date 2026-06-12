# Research: sources/ccache/src/ccache/compiler/msvc.cpp

## Purpose
`msvc.cpp` encapsulates MSVC-specific handling of `/showIncludes` output. It both extracts include paths from the localized diagnostic prefix format and strips those lines from stdout before ccache replays compiler output to the user or serializes results.

## Important APIs/data structures
- `get_includes_from_msvc_show_includes(std::string_view file_content, std::string_view prefix)`: scans mixed stdout content and returns included-file paths as `std::string_view`s.
- `strip_includes_from_msvc_show_includes(const Context& ctx, util::Bytes&& stdout_data)`: removes include-report lines from stdout in auto-depend mode.
- Uses `util::split_into_views`, `util::Tokenizer`, `util::Bytes`, and `Context` fields `auto_depend_mode`, `config.compiler_type()`, and `config.msvc_dep_prefix()`.

## Control flow
- `get_includes_from_msvc_show_includes` iterates line-like views split on `\r` and `\n`, checks whether a line starts with the configured prefix, skips following whitespace, and records the non-empty suffix as an include path.
- `strip_includes_from_msvc_show_includes` is a no-op unless stdout is non-empty, auto-depend mode is active, and the configured compiler type is `msvc`.
- When enabled, it tokenizes stdout including delimiters, copies only lines that do not start with the configured include prefix, and returns the filtered byte buffer.

## Dependencies
- Includes `msvc.hpp`, `context.hpp`, and `util/string.hpp`.
- Uses utility tokenization and string predicates rather than regexes or locale-aware parsers.

## Integration points
- `ccache.cpp` uses `get_includes_from_msvc_show_includes` when deriving result keys from `/showIncludes` output in depend mode.
- `ccache.cpp:rewrite_stdout_from_compiler` and output replay paths use `strip_includes_from_msvc_show_includes` to prevent dependency chatter from being cached or echoed as normal stdout.
- Behavior is sensitive to `Config::msvc_dep_prefix`, which allows localized or customized prefixes.

## Risks
- Parsing is prefix-based and assumes the prefix fully identifies include-report lines. If MSVC or clang-cl output changes format, dependency extraction can miss files or strip unrelated output.
- Returned `std::string_view`s from `get_includes_from_msvc_show_includes` point into the original content buffer, so callers must not outlive that source storage.
- `strip_includes...` intentionally activates only for `CompilerType::msvc`, which means clang-cl and similar toolchains rely on higher-level routing decisions to avoid mismatches.

## Test/build signals
- These functions are good unit-test targets because they are pure transformations over supplied buffers plus minimal context state.
- Regression coverage should include localized prefixes, CRLF handling, empty lines, and mixed stdout messages.
