# Research: sources/flex/src/filter.c

## Purpose
This file implements postprocessing filters for flex output, including external command chains, internal filter callbacks, output duplication to header files, and line-directive repair after M4 expansion.

## Important APIs/data structures
- Filter constructors: `filter_create_ext` and `filter_create_int`.
- Execution helpers: `filter_apply_chain`, `filter_truncate`, `filter_tee_header`, and `filter_fix_linedirs`.
- Global head pointer: `output_chain`.
- `struct filter` links external argv-based filters and internal callback-based filters.

## Control flow
- Filters are assembled as a linked chain.
- `filter_apply_chain()` recursively forks from the tail back toward the head so every filter becomes a child of the main flex process, wiring stdout of one stage to stdin of the next.
- `filter_tee_header()` duplicates generated output into both C and header streams while seeding M4 header-specific defines.
- `filter_fix_linedirs()` scans output line by line, rewrites generated `#line` directives, and squeezes redundant blank lines in generated code regions.

## Dependencies
- Depends on `flexdef.h`, POSIX process/pipe APIs, regex state for line-directive detection, and global environment/control settings.

## Integration points
- Sits between `gen.c` output and final emitted scanner/header files.
- Supports both external tools and internal postprocessing logic.

## Risks
- Process and stdio manipulation is intricate; the comments explicitly call some stdin rebinding steps “evil hacks.”
- Error handling is fatal in many paths, and portability across unusual libc/stdio implementations may be fragile.
- Header teeing and line-fixing rely on consistent M4 and directive conventions.

## Test/build signals
- The existence of specialized filters for header generation and line directives shows output postprocessing is a deliberate stage in flex’s code-emission pipeline.
