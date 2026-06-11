# Research: sources/babeltrace/tools/format-cpp.sh

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/babeltrace/tools/format-cpp.sh`
- Purpose: C++ formatter wrapper enforcing a specific `clang-format` major version and running it over the repo or a subtree.
- Important symbols/deps: `expected_formatter_major_version=19`; `format_cpp()` probes `--version`, validates version string, then `find`s `*.cpp`/`*.hpp` and formats them with `xargs`; honors `FORMATTER`.
- Integration/risk/study: build-tooling guardrail for consistent formatting; version-string matching is intentionally strict and may fail on nonstandard distro packaging names even when the binary is functionally compatible.
