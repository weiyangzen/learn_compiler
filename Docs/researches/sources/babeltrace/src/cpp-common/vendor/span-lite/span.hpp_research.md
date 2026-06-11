# Research: sources/babeltrace/src/cpp-common/vendor/span-lite/span.hpp

Source group: `group-000019-2e89e8b0f443`
Grouped report: `Docs/researches/groups/group-000019-2e89e8b0f443_research.md`

## `sources/babeltrace/src/cpp-common/vendor/span-lite/span.hpp`
- Purpose: vendored `span-lite` single-header implementation of `nonstd::span`, with a compatibility path that aliases to `std::span` when C++20 `<span>` is available and selected.
- Important configuration: version macros (`span_lite_MAJOR/MINOR/PATCH`), backend selection (`span_CONFIG_SELECT_SPAN`, `span_USES_STD_SPAN`), feature toggles (`span_FEATURE_*`), exception/contract controls (`span_CONFIG_NO_EXCEPTIONS`, `span_CONFIG_CONTRACT_*`), and portability feature probes (`span_HAVE_*`, `span_CPP*_OR_GREATER`).
- Important symbols: `nonstd::span_lite::span<T, Extent>`, `dynamic_extent`, `with_container`, `make_span`, `as_bytes`, `as_writable_bytes`, optional comparison helpers, and tuple/structured-binding support for static extents.
- Dependencies/integration: depends only on standard library headers plus optional `nonstd/span.tweak.hpp`; acts as a portability layer for contiguous buffer views in older toolchains and can interoperate with standard containers, arrays, and pointers.
- Risks: behavior varies heavily by compile flags and language version; contract failures may `throw` or `std::terminate`; some constructors expose lifetime risks for `initializer_list`; byte-view helpers use `reinterpret_cast`; macro-heavy portability code is hard to debug and sensitive to include order/config macros.
- Study notes: the file is split into two implementations, “use `std::span`” vs “emulate span”; the emulation includes its own trait layer (`std11`, `std17`, `std20`) and SFINAE container detection, which is central to understanding constructor availability.
