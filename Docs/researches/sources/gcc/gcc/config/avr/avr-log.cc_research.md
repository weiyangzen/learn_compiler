# Research: sources/gcc/gcc/config/avr/avr-log.cc

## Purpose
This file implements AVR backend developer logging and dump formatting. It provides a printf-like interface with GCC-aware format codes for trees, RTL, passes, locations, modes, and register classes, plus option-driven enabling of log categories.

## Important APIs/data structures
- Global `avr_log_t avr_log`
- `avr_vdump(FILE *stream, const char *caller, ...)`
- Internal workers `avr_log_vadump(FILE*, const char*, va_list)` and `avr_forward_to_printf(FILE*, const char*, va_list)`
- `avr_log_set_avr_log(void)`

## Control flow
- `avr_vdump` selects `dump_file` when the caller passes `NULL`, then delegates to `avr_log_vadump`.
- `avr_log_vadump` scans the format string character by character, handling AVR-specific `%` codes such as `%r`, `%t`, `%T`, `%P`, `%H`, `%?`, `%!`, and `%A`, while forwarding standard integer-style formats to `fprintf`.
- `avr_forward_to_printf` recognizes a limited subset of standard width/length integer formats and consumes the corresponding variadic arguments.
- `avr_log_set_avr_log` parses the `-mlog=` option string, optionally prints the enabled categories, and sets bits in the global `avr_log` structure.

## Dependencies
- GCC internals for trees, RTL, current pass state, register classes, locations, and dump files.
- AVR option globals such as `TARGET_ALL_DEBUG` and `avropt_log_details`.

## Integration points
- Used by AVR backend developers through macros like `avr_dump`, `avr_edump`, and `avr_fdump` mentioned in the file comment.
- Hooks backend option parsing into a fine-grained logging facility.
- Supports debugging of passes and transformations elsewhere in the AVR backend, including the fuse-move pass support header in this subset.

## Risks
- Custom variadic formatting is error-prone; mismatched format codes and argument types can crash or corrupt output.
- `avr_forward_to_printf` intentionally supports only a narrow subset of `printf` syntax.
- `%A` abort support is useful for debugging but dangerous if left in reachable paths.

## Test/build signals
- Compile-time validation catches many type/reference issues, but runtime dump tests are valuable for format behavior.
- Option parsing tests for `-mlog=` can verify category activation and info output.
