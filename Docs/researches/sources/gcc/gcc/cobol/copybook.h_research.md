# Research: sources/gcc/gcc/cobol/copybook.h

## Purpose
`copybook.h` declares the state and APIs used to support COBOL `COPY` processing. It tracks the currently requested copybook, replacement rules, directory and suffix search policy, scanner mode transitions, and quoted-vs-symbolic copybook naming behavior.

## Important APIs/Data Structures
- Scanner/source-stack entry points: `copy_mode_start`, `cobol_filename()`, `cobol_filename(const char*, ino_t)`, and the `scanner_parsing*` functions.
- `replace_type_t` and `copybook_replace_t` classify replacement rules as string, token, or pseudo-text replacements.
- `copybook_elem_t` stores source/library locations, literal flags, file descriptor, regex/replacement state, and default suffixes.
- `copybook_t` owns search directories plus a single mutable `copybook_elem_t book` representing the active COPY operation.
- Helpers such as `dequote`, `transform_name`, `source`, `library`, `replacement`, `open`, `directory_add`, and `extensions_add` define the state transitions.

## Control Flow
Parser code sets source/library names and replacement rules into the global `copybook` object. `copybook_t::open` clears prior state, records the requested source name, and iterates configured directories until `copybook_elem_t::open_file` succeeds. Literal names are dequoted and opened directly; symbolic names may be transformed through environment variables and suffixed search patterns.

## Dependencies
The header assumes `YYLTYPE`, `FILE`, `ino_t`, GCC allocation helpers, and utility functions are visible from includers. It is designed to be paired with the implementation in `cdf-copy.cc`.

## Integration Points
`cdf.y` uses this API while parsing `COPY` directives. The scanner and input-file stack use the filename and parsing-state hooks, and option handling can extend directory and suffix search policy.

## Risks
The design is stateful and mutable, with one global active `copybook` object. Raw pointers, manual allocation, and the `clear()` comment noting replacement cleanup are the main maintenance risks. There is also a subtle file-descriptor risk in `clear()` because it closes only when `fd` is truthy, not specifically when `fd != -1`.

## Test/Build Signals
Signals include successful directory/suffix resolution, correct literal-name dequoting, proper recursion detection through `cobol_filename`, and stable scanner state around nested COPY processing. Build success depends on parser, scanner, and implementation code agreeing on these declarations.
