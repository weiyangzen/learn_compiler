# Research: sources/coccinelle/bundles/pyml/pyml-current/pyutils.ml

## Purpose
`pyutils.ml` collects general utility functions for PyML and its tests that do not require Python initialization. The helpers focus on string parsing, safe resource handling, temporary files, pipes, and stdin redirection.

## Important APIs/Data Structures
- Parsing/string helpers:
  `option_find`, `substring_between`, `int_of_octal`, `int_of_hex`, `split_left_on_char`, `split_right_on_char`, `trim_carriage_return`.
- I/O helpers:
  `input_lines`, `write_and_close`.
- Resource-management helpers:
  `with_temp_file`, `with_pipe`, `with_stdin_from`, `with_channel_from_string`, `with_stdin_from_string`.
- Uses `Fun.protect` for cleanup safety and `Stdcompat.In_channel.with_open_bin` for file reopening.

## Control Flow
- Most helpers are straight-line wrappers around standard-library behavior.
- `input_lines` reads until `End_of_file`, normalizing trailing `\r` on each line.
- `with_temp_file` writes given contents into a temporary file, closes the writer, reopens the file for reading, invokes the callback, and removes the file in a `finally` block.
- `with_pipe` creates a Unix pipe, exposes input and output channels to a callback, and closes both ends afterward.
- `with_stdin_from` duplicates `Unix.stdin`, redirects it to another channel for the duration of a callback, then restores the original descriptor.
- The string-backed stdin/channel helpers are compositions on top of `with_pipe` and `with_stdin_from`.

## Dependencies
- `Stdcompat` is opened for portable helpers, especially `Stdcompat.In_channel`.
- `Unix` for descriptors, pipes, dup/dup2, and stdin redirection.
- Standard modules `Filename`, `String`, `List`, `Fun`.

## Integration Points
- `pyml_tests.ml` uses these helpers for testing file loading and interactive input paths.
- The generic helpers are suitable for other PyML code that must work before Python is initialized.

## Risks
- `trim_carriage_return` assumes the string is non-empty before indexing the last character.
- The Unix-based helpers are inherently platform-sensitive; tests already gate some call sites to Unix only.
- Descriptor redirection is process-global for the callback duration, so concurrent use would be unsafe.

## Test/Build Signals
- `pyml_tests.ml` exercises `with_temp_file` and stdin redirection helpers directly.
- No separate build logic is present, but failures here would show up as test harness or interactive-loop regressions.
