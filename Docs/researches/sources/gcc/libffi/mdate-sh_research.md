# Research: sources/gcc/libffi/mdate-sh

## Purpose
This shell utility prints a file or directory modification date in a stable human-readable form such as `1 January 1970`. It is a vendored Automake helper used during generated-file and release workflows rather than libffi runtime execution.

## Important APIs/Data Structures
The script's main interfaces are its command-line flags `--help` and `--version` plus the `error()` helper. Internally it relies on `ls`, `date`, shell `set`/`shift`, locale variables, and month-name case tables to parse timestamps portably.

## Control Flow
It starts by normalizing shell behavior for Zsh, parsing flags, and forcing `LANG`, `LC_ALL`, and `LC_TIME` to `C`. It probes the local `ls` format using `/`, derives where the month fields appear, then parses the target file's `ls -l` output. If `ls` reports time instead of year, the script compares the file month to the current month to infer whether the file belongs to the current or previous year.

## Dependencies
It depends on portable POSIX shell behavior plus host implementations of `ls`, `date`, `expr`, and locale handling. The script intentionally avoids assuming GNU-only behavior where possible.

## Integration Points
This is build-system support code. It matters indirectly anywhere generated files or release processes need reproducible date strings, but it does not interact with libffi ABIs or runtime code paths.

## Risks
The parser is intentionally heuristic because `ls` output is not a robust machine interface. It can misparse unusual owner names, localized output if locale forcing fails, or nonstandard `ls` layouts on niche platforms.

## Test/Build Signals
The expected signal is simply correct output for a known file path across supported shells. Build systems relying on generated timestamps will fail obviously if this script exits nonzero or emits malformed dates.
