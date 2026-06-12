# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_options.c

## Purpose
Implements shared libarchive option parsing helpers that convert textual option specifications into callback invocations on format- or filter-specific handlers.

## Important APIs/data structures
- `_archive_set_option`: validates a single module/option/value triple and normalizes empty strings to `NULL`.
- `_archive_set_either_option`: tries both a format option handler and a filter option handler, combining their result codes.
- `_archive_set_options`: parses comma-separated option strings with optional `module:option=value` syntax.
- `option_handler`: callback type declared in `archive_options_private.h`.
- `parse_option`: internal splitter that mutates a duplicated option buffer in place.

## Control flow
Single-option handling checks the archive magic/state, rejects empty option names, then delegates to the supplied handler. Special return codes are interpreted consistently: `ARCHIVE_WARN - 1` means unknown module name and `ARCHIVE_WARN` means undefined option. Bulk parsing duplicates the input string, then repeatedly breaks it into module/option/value segments separated by commas, colons, and equals signs. `!option` syntax maps to a `NULL` value, and `__ignore_wrong_module_name__=1` enables a compatibility mode that suppresses module-name errors for the rest of the parse. Final status is `OK`, `WARN`, or `FAILED` depending on whether all, some, or none of the parsed options succeeded.

## Dependencies
- `archive_options_private.h` for the callback type and archive internals.
- `archive_check_magic` and `archive_set_error` from the internal archive core.
- Standard `strdup`, `strchr`, `strlen`, `strcmp`, and `free`.

## Integration points
Higher-level `archive_read`, `archive_write`, filter, and format modules can route public option APIs through these helpers rather than reimplementing string parsing and error mapping. `_archive_set_either_option` specifically mediates between format and filter namespaces.

## Risks
The parser mutates a duplicated buffer in place, so any future caller that passes nonstandard separator conventions will not be supported. The sentinel return code `ARCHIVE_WARN - 1` is a non-obvious contract between this file and its handlers. The special `__ignore_wrong_module_name__` knob is effectively hidden behavior and can mask configuration mistakes if used broadly.

## Test/build signals
Key test signals are parsing of bare options, `module:option=value`, negated `!option`, empty fields, comma-separated batches, mixed success/failure batches, and the ignore-wrong-module-name escape hatch. Build coupling is moderate: the file depends on archive core error/state conventions but no large external subsystems.

