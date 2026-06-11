## `sources/babeltrace/src/cpp-common/bt2c/unicode-conv.cpp`
Purpose: implements `bt2c::UnicodeConv`, a small UTF-16/UTF-32 to UTF-8 adapter around GLib `g_iconv`.

Important symbols/configuration: `invalidGIConv` uses `reinterpret_cast<GIConv>(-1)` as the sentinel; `_justDoIt()` lazily opens one converter per source encoding, resizes `_mBuf` to a safe upper bound (`codepoints * 4`), runs `g_iconv`, and returns a `ConstBytes` view into the internal buffer. Destructor closes any opened descriptors with `tryCloseGIConv()`.

Dependencies: GLib `g_iconv_open/g_iconv/g_iconv_close`, `common/assert.h` for `BT_ASSERT`, `cpp-common/bt2/exc.hpp` plus logging macros for throwing `bt2::Error`, and local aliases/logger types from the header.

Integration role: this is a reusable low-level conversion utility for libbabeltrace2 code that needs UTF-8 output while participating in the project’s logging/error-cause stack.

Risks: returned bytes alias `_mBuf`, so any subsequent conversion invalidates prior results; the class is not thread-safe; successful conversion assumes `g_iconv` consumes all input and asserts that in debug builds; zero-length / malformed / incomplete input paths rely entirely on `g_iconv` error behavior.

Study notes: conversion descriptors are cached, so repeated calls avoid reopen cost; all four public entrypoints are thin wrappers selecting encoding name and code-unit size.

## `sources/babeltrace/src/cpp-common/bt2c/unicode-conv.hpp`
Purpose: declares the Unicode conversion API and documents its usage contract.

Important symbols/configuration: public API is four methods, `utf8FromUtf16Be/Le()` and `utf8FromUtf32Be/Le()`. Private `_justDoIt()` centralizes conversion. State includes a child `Logger`, four `GIConv` handles, and `_mBuf`.

Dependencies: `<glib.h>`, `logging.hpp`, and `aliases.hpp` for `ConstBytes`.

Integration role: header-level façade exposing a consistent Babeltrace-native conversion primitive with explicit error semantics and lifetime rules.

Risks: the contract is easy to misuse because `ConstBytes` points into internal mutable storage; precondition says `data.data()` must be non-null; docs explicitly require libbabeltrace2 context because errors append to thread-local cause state.

Study notes: the Doxygen comments are strong enough to treat this as an ABI/behavioral contract, especially around non-thread-safety and returned-buffer lifetime.

## `sources/babeltrace/src/cpp-common/bt2c/uuid.hpp`
Purpose: provides a value type (`Uuid`) and non-owning view (`UuidView`) for 16-byte UUIDs, plus formatting support.

Important symbols/configuration: `UuidView` wraps a `const uint8_t*`, offers `str()`, comparisons via `bt_uuid_compare`, iteration, and `isNil()`. `Uuid` owns `std::array<Val, 16>`, can be built from raw bytes, string form, or a view, and can `generate()` via `bt_uuid_generate`. `format_as(const bt2c::Uuid&)` integrates with `{fmt}`.

Dependencies: `common/uuid.h` for `BT_UUID_LEN`, `BT_UUID_STR_LEN`, parse/format/compare/generate helpers, and `common/assert.h`.

Integration role: this is the typed UUID abstraction used by higher-level C++ code instead of raw `bt_uuid_t` buffers or raw strings.

Risks: constructors from `std::string_view` and raw pointer rely on preconditions plus `BT_ASSERT`; invalid UUID strings are debug-checked, not gracefully rejected in the constructor. `UuidView` lifetime is borrowed and must not outlive the underlying bytes.

Study notes: implicit conversion both ways is intentional, making APIs ergonomic but also easy to hide copies. Ordering and equality are delegated to the C UUID helpers, so semantics stay aligned with existing C code.

## `sources/babeltrace/src/cpp-common/bt2c/val-req.hpp`
Purpose: defines a generic schema-validation framework for JSON-like values, parameterized by a value type `ValT` and an operations shim `ValOpsT`.

Important symbols/configuration: core base `ValReq`; type enum `ValType`; concrete validators `ValHasTypeReq`, `AnyIntValReq`, `UIntValReq`, `SIntValReq`, `IntValInRangeReq`, `ScalarValInSetReq`, `ArrayValReq`, `ObjValPropReq`, and `ObjValReq`. Shared ownership is standardized via `using SP = std::shared_ptr<const ValReq>`. Validation errors use logging plus exception macros, and `TextLoc` is threaded through for diagnostics.

Dependencies: `logging.hpp`, `exc.hpp`, `text-loc.hpp`, STL containers/limits/optional-adjacent types, and `{fmt}`-style formatting functions used in error text.

Integration role: this is foundational infrastructure for multiple validation systems, explicitly called out for component parameters and JSON value requirements. It turns value-shape rules into composable trees with consistent error reporting.

Risks: the template contract for `ValOpsT` is large and strict. `AnyIntValReq::_validate()` directly calls `val.isUInt()/isSInt()` instead of going through `ValOpsT`, which weakens abstraction and means `ValT` must expose those methods. Several constructors document `min <= max` as a precondition but do not enforce it at runtime. Error handling assumes libbabeltrace2 thread-local error context is available.

Study notes: object validation is two-pass: first required-property presence, then per-property validation and unknown-property filtering. `ScalarValInSetReq` uses `std::set` specifically to make human-readable error lists deterministic.

## `sources/babeltrace/src/cpp-common/bt2c/vector.hpp`
Purpose: provides a fast unordered-remove helper for `std::vector`.

Important symbols/configuration: `vectorFastRemove(vec, idx)` moves `vec.back()` into `vec[idx]` when `idx` is not already the last element, then `pop_back()`s.

Dependencies: `<vector>` and `common/assert.h` for the debug bounds check.

Integration role: utility for hot paths where element order is irrelevant and erase-by-swap is preferable to shifting tail elements.

Risks: this intentionally destroys ordering. It also requires `T` to be move-assignable for the fast path.

Study notes: behavior mirrors GLib’s `remove_index_fast`, making it a bridge utility for codebases mixing GLib and STL idioms.

## `sources/babeltrace/src/cpp-common/bt2s/span.hpp`
Purpose: wraps vendored `span-lite` into the project namespace/configuration.

Important symbols/configuration: sets `span_FEATURE_MAKE_SPAN 1`; toggles `span_CONFIG_CONTRACT_LEVEL_ON/OFF` based on `BT_DEBUG_MODE`; re-exports `nonstd::span` and `nonstd::dynamic_extent` under `bt2s`.

Dependencies: `cpp-common/vendor/span-lite/span.hpp`.

Integration role: establishes a single project-wide span type and config surface, avoiding direct dependency on `std::span` availability.

Risks: contract checking behavior changes with build mode; this wrapper bakes compile-time configuration into all includers.

Study notes: this is a namespace and config shim, not an implementation file; ABI/behavior mostly comes from vendored `span-lite`.

## `sources/babeltrace/src/cpp-common/vendor/REUSE.toml`
Purpose: declares SPDX licensing metadata for vendored third-party code.

Important symbols/configuration: annotates `fmt/*.h` and `fmt/*.cc` as MIT with Victor Zverovich copyright, and `wise-enum/*.h` as BSL-1.0 with Nir Friedman copyright.

Dependencies: REUSE tooling/ecosystem rather than runtime code.

Integration role: supports compliance and provenance tracking for bundled dependencies.

Risks: scope is pattern-based; new vendored files outside the annotated globs would need separate coverage.

Study notes: useful when assessing whether the adjacent vendor directory is locally modified or treated as upstream-imported code.

## `sources/babeltrace/src/cpp-common/vendor/fmt/args.h`
Purpose: implements fmt’s dynamic argument storage layer for runtime-built argument lists.

Important symbols/configuration: `detail::dynamic_arg_list` owns heap-stable nodes for copied arguments; `dynamic_format_arg_store<Context>` stores contiguous `basic_format_arg`s plus named-argument metadata, with `push_back`, `clear`, `reserve`, and implicit conversion to `basic_format_args<Context>`.

Dependencies: `format.h`/base fmt core types, STL `vector`, `memory`, `functional`.

Integration role: enables Babeltrace code to build fmt argument packs dynamically instead of using only compile-time variadics, which matters for logging and generic formatting paths.

Risks: copied values may allocate; named-argument handling inserts a sentinel-like metadata entry at `data_[0]`, so consumers depend on fmt’s internal layout contract. Stored references can outlive referents if callers misuse `std::reference_wrapper`.

Study notes: the design separates contiguous argument descriptors from non-relocatable owned payloads, which is the key lifetime/ABI trick in this file.

## `sources/babeltrace/src/cpp-common/vendor/fmt/base.h`
Purpose: core of the vendored fmt library for char/UTF-8 formatting, argument typing, parsing, buffering, and output.

Important symbols/configuration: `FMT_VERSION 120100`; extensive feature-detection macros (`FMT_USE_CONSTEXPR`, `FMT_USE_CONSTEVAL`, `FMT_USE_EXCEPTIONS`, `FMT_API`, `FMT_UNICODE`, etc.); major public types include `basic_string_view`, `parse_context`, `basic_format_arg`, `basic_format_args`, `context`, `formatter`, `format_string`, `make_format_args`, `format_to`, `formatted_size`, `print`, and `println`. Internally, `detail::type_mapper`, `value`, `buffer`, `iterator_buffer`, and format-spec parsers drive most behavior.

Dependencies: standard library headers plus other fmt headers; platform/compiler feature macros heavily influence code paths and ABI/export semantics.

Integration role: this is the formatting substrate likely used throughout Babeltrace C++ code, including custom `format_as()` hooks like `bt2c::Uuid`.

Risks: this is large, macro-driven infrastructure with compile-time/runtime dual behavior; changing macros or upgrading fmt can affect symbol visibility, constexpr parsing, exception behavior, Unicode assumptions, and binary size. It explicitly forbids formatting arbitrary non-void pointers and uses compile-time format checking when possible.

Study notes: for repository study, focus on `basic_format_arg(s)`, `formatter<>`, `format_string`, and the parse/dispatch pipeline; those are the integration points Babeltrace code actually extends.

## `sources/babeltrace/src/cpp-common/vendor/fmt/chrono.h`
Purpose: adds fmt formatting support for chrono durations, `std::tm`, and date/time-like types.

Important symbols/configuration: `FMT_SAFE_DURATION_CAST` defaults on; provides safe conversion helpers, `gmtime()` wrapper, chrono format parsing (`parse_chrono_format`), `tm_writer`, `duration_formatter`, and `formatter<>` specializations for `std::chrono::duration`, `std::tm`, `sys_time`, `utc_time`, `local_time`, and fallback `weekday/day/month/year/year_month_day` types.

Dependencies: `<chrono>`, `<ctime>`, `<locale>`, `<ostream>`, other fmt core facilities from `format.h`.

Integration role: extends the project’s vendored fmt stack so Babeltrace code can format timestamps, durations, and calendar-like objects with fmt syntax instead of bespoke printers.

Risks: behavior depends on locale support, platform `gmtime_r/gmtime_s` availability, and chrono library feature macros. Time-zone handling is partial for some fallback paths, and some format combinations intentionally throw `format_error` (`no timezone`, `no date`, invalid precision/specifiers). Safe conversion guards add correctness but also more branches and exception paths.

Study notes: the file is mostly formatter machinery; the key operational pieces are the chrono-spec parser, `tm_writer` for actual emission, and the duration/unit formatting logic that decides between raw value formatting and `%`-style chrono formatting.
