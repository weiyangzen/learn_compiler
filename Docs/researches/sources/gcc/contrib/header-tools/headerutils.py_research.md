# Research: sources/gcc/contrib/header-tools/headerutils.py

## Purpose
`headerutils.py` is the shared utility library for the `contrib/header-tools` suite. It encapsulates include parsing, macro extraction, serialized include metadata, GCC-tree file discovery, and helper routines for invoking incremental builds.

## Important APIs/data structures
The central abstraction is the include-info tuple documented in comments as `[base, path, direct includes, conditional includes, consumed macros, defined macros, cached source, include-line map]`. Construction helpers include `process_ii`, `process_ii_macro`, `process_ii_src`, and `process_ii_macro_src`. Other important APIs are `find_pound_include`, `find_pound_define`, `find_pound_if`, `find_gcc_files`, `find_unique_include_list`, `find_replace_include`, `get_make_output`, and `get_make_output_parallel`.

## Control flow
Most functions are stateless helpers. `process_include_info` is the key parser: it reads a file, tracks preprocessor nesting, records direct and conditional includes, optionally captures defined and referenced macros, and optionally keeps original source lines. Build helpers synthesize `make` commands, launch them with `subprocess`, and reinterpret certain warnings as hard failures. Serialization helpers persist include/macro summaries using `pickle` or plain sidecar files.

## Dependencies
Depends on Python stdlib modules including `subprocess`, `pickle`, and `multiprocessing`, plus external shell tools like `find` and `make`.

## Integration points
Every script in `header-tools` imports from this module. It is the main contract defining how include and macro data are represented across counting, graphing, replacement, and reduction workflows.

## Risks
Many routines assume GCC-specific layouts, basename uniqueness, and shell command availability. Some helpers mutate lists in place, and build invocation uses shell strings rather than structured arguments. There are also minor tuple-shape inconsistencies in comments versus `empty_iinfo`.

## Test/build signals
No dedicated tests are present here. Practical validation comes from dependent tools successfully parsing includes and from build helpers returning zero after header transformations.
