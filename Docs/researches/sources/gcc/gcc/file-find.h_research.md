# Research: sources/gcc/gcc/file-find.h

## Purpose
`file-find.h` declares the data structures and functions used by GCC helper programs to maintain prefix search lists and locate files relative to those prefixes.

## Important APIs/Data Structures
- `struct prefix_list`: singly linked list node containing one prefix string and a `next` pointer.
- `struct path_prefix`: search-list wrapper with `plist`, `max_len`, and a descriptive `name`.
- `find_file_set_debug`: enables or disables lookup diagnostics.
- `find_a_file`: searches for a named file in a prefix list using a requested access mode.
- `add_prefix` and `add_prefix_begin`: add search prefixes at the end or beginning of a list.
- `prefix_from_env` and `prefix_from_string`: populate a `path_prefix` from environment or raw path strings.

## Control Flow
The header itself has no implementation flow. Callers initialize a `path_prefix`, add prefixes manually or from a path string, optionally enable debugging, and then call `find_a_file` for each tool or data file they need to locate.

## Dependencies
- Requires C/C++ declarations for `bool` and the access-mode constants used by callers.
- Implemented by `file-find.cc`.
- Consumed by GCC helper executables rather than the core compiler driver implementation in `gcc.cc`, which has a separate specialized search routine.

## Integration Points
- Shared contract for `collect2.cc`, `gcc-ar.cc`, and other helper tools that need portable file lookup.
- `path_prefix::name` gives callers a hook for descriptive configuration or diagnostics outside this module.
- The linked-list representation is intentionally simple and compatible with process-lifetime prefix tables.

## Risks
- The structures expose raw pointers and no ownership API, so callers must initialize fields correctly and understand allocation lifetime.
- `max_len` is part of the public structure but must match the actual longest prefix for safe buffer sizing in `find_a_file`.
- Prefix strings are stored as `const char *` but are allocated internally when added through helper functions.

## Test/Build Signals
- Header correctness is validated by compiling both the implementation and consumers with matching structure layouts.
- Useful tests instantiate empty and populated `path_prefix` objects and verify lookup behavior through `file-find.cc`.
