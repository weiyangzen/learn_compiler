# Research: sources/cmake/Utilities/std/cm/bits/container_helpers.hxx

## Purpose

This header backfills standard container helper functions into namespace `cm` for older language modes and older MSVC releases. It lets the rest of the compatibility library use a mostly modern API surface even when the real standard library is missing pieces like `cbegin`, `size`, `data`, or `ssize`.

## Important APIs/Data Structures

- The namespace exports `begin` and `end` directly from `std`.
- For pre-C++14 builds it defines `cbegin`, `cend`, `rbegin`, `rend`, `crbegin`, and `crend`, including overloads for containers, C arrays, and `std::initializer_list`.
- For pre-C++17 builds it defines `size`, `empty`, and `data`, again with overloads for containers, arrays, and initializer lists.
- For pre-C++20 builds it defines `ssize`, with signed-size deduction using `std::make_signed` and `std::common_type`.
- In newer language modes it aliases the real standard-library implementations with `using std::...`.

## Control Flow

- The file is almost entirely compile-time control flow driven by `__cplusplus`, `_MSVC_LANG`, and `_MSC_VER`.
- Each API family has a fallback branch for older language modes and a `using std::...` branch for newer modes.
- Older MSVC versions receive special handling that drops `constexpr`/`noexcept` in places where those compilers cannot support the modern signatures.

## Dependencies

- Required headers are narrowly selected based on language mode: `<iterator>` is always kept, while `<initializer_list>`, `<cstddef>`, and `<type_traits>` are included only for the older-standard branches that need them.
- All functionality depends on standard-library container conventions such as `.begin()`, `.end()`, `.size()`, `.empty()`, and `.data()`.

## Integration Points

- Other `cm` compatibility headers can include this file and call `cm::size`, `cm::data`, or `cm::ssize` without caring whether the host standard library natively provides them.
- The design keeps call sites uniform across compilers and standard versions, reducing conditional code elsewhere in the compatibility layer.

## Risks

- The header assumes standard container member APIs exist where used. Non-conforming custom containers may not work with these wrappers.
- The compile-time condition set is subtle; if feature-detection macros and compiler language mode disagree, the wrong branch could be selected.
- The pre-C++ fallback overload set is broad enough that overload-resolution surprises are possible for unusual container-like types.

## Test/Build Signals

- Successful compilation in multiple language modes is the main signal this file is doing its job.
- The presence of explicit `_MSC_VER < 1900` branches shows this header is expected to support very old toolchains, so cross-compiler CI is particularly relevant.
- There are no runtime tests here; correctness is mostly compile-time API availability plus whatever downstream tests exercise callers.
