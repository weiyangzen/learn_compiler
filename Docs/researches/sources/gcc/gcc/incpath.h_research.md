# Research: sources/gcc/gcc/incpath.h

## Purpose
`incpath.h` declares the public internal interface for GCC include-path assembly. It defines the include-chain categories and exposes the functions that other front-end and preprocessor setup code uses to build and register search paths.

## Important APIs/Data Structures
- `enum incpath_kind`
  - `INC_QUOTE`: search path for `#include "foo"`.
  - `INC_BRACKET`: search path for `#include <foo>`.
  - `INC_SYSTEM`: system include directories.
  - `INC_AFTER`: post-system include directories.
  - `INC_EMBED`: search path for `#embed <foo>`.
- Function declarations:
  - `split_quote_chain()`
  - `add_path(char *, incpath_kind, int, bool)`
  - `register_include_chains(cpp_reader *, const char *, const char *, const char *, int, int, int)`
  - `add_cpp_dir_path(struct cpp_dir *, incpath_kind)`
  - `get_added_cpp_dirs(incpath_kind)`
- `struct target_c_incpath_s`
  - Holds two target hooks:
    - `extra_pre_includes`
    - `extra_includes`
- Global hook table:
  - `extern struct target_c_incpath_s target_c_incpath`

## Control Flow
This header defines the API boundaries rather than active logic. Typical use is:
1. Call `add_path` or `add_cpp_dir_path` repeatedly to accumulate directory fragments by category.
2. Optionally call `split_quote_chain` when command-line semantics require quote-only handling.
3. Call `register_include_chains` once to normalize the chains, add defaults and target extras, and hand the final result to cpplib.
4. Use `get_added_cpp_dirs` for inspection after setup if needed.

## Dependencies
- Declares interactions with cpplib through opaque references to `cpp_reader` and `cpp_dir`.
- The target hook structure assumes GCC target initialization code will provide function pointers or accept the defaults from `incpath.cc`.

## Integration Points
- Shared by front-end driver code and include-path setup code that must cooperate with cpplib.
- The `INC_EMBED` enum value shows this API has been extended beyond ordinary include resolution into embed search handling.
- `target_c_incpath` is the explicit extension point for per-target include policy adjustments.

## Risks
- The API uses raw `char *` ownership for `add_path`; callers need to honor the expectation that the path is heap-allocated and later owned by the include-path subsystem.
- `int` parameters such as `cxx_aware`, `stdinc`, and `verbose` encode booleans in C style, so misuse is easy if call sites are unclear.
- Because the header exposes category ordering implicitly through the enum, changes to ordering semantics require careful coordination with `incpath.cc`.

## Test/Build Signals
- Standalone validation is minimal because this is a declaration header.
- Mismatches between declarations here and implementations in `incpath.cc` would surface immediately at compile or link time.
- The practical runtime signal is successful cpplib configuration: if the signatures stay stable but semantics drift, failures appear as wrong include search behavior rather than direct crashes.
