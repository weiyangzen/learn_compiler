# Research: sources/cmake/Utilities/std/cm/bits/fs_path.cxx

## Purpose

This translation unit implements CMake's fallback `cm::filesystem::path` behavior when native `std::filesystem` support is unavailable. It provides UTF-8 decoding support, path tokenization, lexical path normalization/relativization, string conversion, iteration, and hashing logic behind the `cm/filesystem` interface.

## Important APIs/Data Structures

- The file only compiles its real implementation when `CMake_HAVE_CXX_FILESYSTEM` is not defined.
- `cm::filesystem::internals::unicode_helper::decode` implements an incremental UTF-8 state machine that classifies bytes and accumulates code points.
- `cm::filesystem::internals::path_parser` is the core internal data structure. It tracks parser state (`before_begin`, `in_root_name`, `in_root_dir`, `in_filename`, `trailing_separator`, `at_end`) and exposes increment/decrement traversal, token peeking, and root/filename consumption helpers.
- Public `path` behavior implemented here includes `operator/=`, `lexically_normal`, `lexically_relative`, `get_generic`, `get_root_name`, `get_root_directory`, `get_relative_path`, `get_parent_path`, `get_filename`, `get_filename_fragment`, `compare_path`, iterator construction/increment/decrement, and `hash_value`.

## Control Flow

- The file is split in two layers: a parser layer in `cm::filesystem::internals`, then higher-level `path` methods that consume parser tokens.
- `path_parser::increment` and `decrement` are explicit state machines. They choose the next token type based on the current parser state and on platform-specific rules for separators, drive letters, and UNC server roots.
- `operator/=` conditionally replaces the current path, keeps the current root name, or inserts a preferred separator depending on whether the appended path is absolute, root-directory-only, or a relative fragment.
- `lexically_normal` parses the path into root parts and relative parts, removes `.` segments, collapses `..` where allowed, preserves unresolved `..` for relative paths, tracks whether a trailing separator should survive, and finally rebuilds the path string.
- `lexically_relative` first checks root compatibility, then skips the common prefix of both paths, counts how many `..` segments are needed from the base, and appends remaining target components.
- Iterator operations wrap `path_parser` so public iteration is delegated to the same tokenization rules as all other path methods.

## Dependencies

- The file depends on the associated `cm/filesystem` declaration header.
- In fallback mode it uses standard headers such as `<algorithm>`, `<cassert>`, `<cstddef>`, `<cstdlib>`, `<functional>`, `<string>`, `<utility>`, and `<vector>`, plus `<cctype>` and `<iterator>` on Windows-like platforms.
- It also depends on `cm/memory`, `cm/string_view`, and `cmext/string_view` for smart-pointer support and lightweight string slicing.

## Integration Points

- This is the implementation backing for the `cm::filesystem` abstraction listed in `sources/cmake/Utilities/std/CMakeLists.txt`.
- The code integrates tightly with `cm::string_view` semantics; parser tokens are mostly lightweight views into the underlying `path_` buffer instead of copied strings.
- Platform behavior is specialized for Windows, Cygwin, and non-Windows environments, so higher-level CMake code can use one `cm::filesystem::path` API across those platforms.
- `hash_value(path const&)` provides a hashing integration point for associative containers keyed by `path`.

## Risks

- Path handling is full of platform edge cases. The file has special branches for drive letters, UNC roots, duplicate separators, and trailing separators, which are easy places for semantic drift from `std::filesystem`.
- `compare_path` appears to assign the boolean result of `compare(...) != 0` into `res` before returning it, which means unequal root names collapse to `1` instead of preserving lexical ordering magnitude/sign. That is acceptable for equality/inequality checks but weaker than a full three-way comparison contract.
- Many functions return `cm::string_view` slices into the underlying `path_` storage. Callers must not assume those slices outlive the owning `path`.
- Since this is only the fallback path implementation, it may behave differently from the native standard library on platforms where feature detection flips between native and fallback builds.

## Test/Build Signals

- The top-level `#if !defined(CMake_HAVE_CXX_FILESYSTEM)` is the main build signal: this file exists specifically to make older or incomplete standard libraries buildable.
- Assertions in iterator increment/decrement indicate expected internal invariants during debug builds.
- The breadth of lexical operations in one file suggests downstream tests should cover normalization, relative-path computation, UNC and drive-letter cases, iterator traversal, and hashing consistency across supported platforms.
