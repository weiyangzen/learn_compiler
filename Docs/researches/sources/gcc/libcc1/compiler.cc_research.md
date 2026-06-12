# Research: sources/gcc/libcc1/compiler.cc

## Purpose
Implements compiler-discovery strategies for libcc1, including target-triplet matching and explicit driver filename selection.

## Important APIs and Data Structures
- `make_regexp` constructs a regex matching `<triplet>-<compiler>`.
- `cc1_plugin::compiler::find` is the base fallback that reports an unspecified compiler.
- `compiler_triplet_regexp::find` compiles a regex, searches for a matching compiler, and returns either an error string or the chosen driver path.
- `compiler_driver_filename::find` bypasses search and returns an explicit filename.

## Control Flow
`make_regexp` escapes regex metacharacters in the compiler basename before prepending the triplet pattern and anchoring the expression. The triplet-search strategy compiles the regex with POSIX regex APIs, optionally logs it under `verbose`, calls `find_compiler` to search the environment, and returns detailed heap-allocated error text on failure. The explicit-filename strategy simply logs and stores the provided path.

## Dependencies
Depends on `compiler.hh`, `findcomp.hh`, POSIX regex wrappers from `xregex.h`, internationalized messages via `intl.h`, and `libiberty` string helpers like `concat`/`xstrdup`.

## Integration Points
This code is part of libcc1's front-end launch path: higher-level code can pick a discovery strategy, resolve a compiler executable, and then use that driver to communicate with cc1 services.

## Risks
Regex construction and search are only as good as the surrounding triplet patterns, so overly broad or narrow triplet regexes can pick the wrong tool or none at all. Error strings are heap-allocated C strings, which implies ownership conventions in callers that are not visible in this file.

## Test/Build Signals
No direct tests are listed, but verbose logging paths suggest this code is debugged in live compiler-discovery scenarios. Successful builds require the regex and compiler-search support headers to remain compatible with these method implementations.
