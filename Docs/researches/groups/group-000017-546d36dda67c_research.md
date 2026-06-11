## `sources/babeltrace/src/cpp-common/vendor/fmt/format.h`
- Purpose: main vendored `{fmt}` implementation header. This visible portion contains platform/feature detection, buffer/allocator primitives, UTF conversion, integer and floating-point formatting engines, argument dispatch, formatter specializations, and top-level `format`/`to_string` APIs.
- Important symbols/config:
  - Compile-time switches such as `FMT_USE_NONTYPE_TEMPLATE_ARGS`, `FMT_USE_RTTI`, `FMT_USE_CONSTEXPR_STRING`, `FMT_REDUCE_INT_INSTANTIATIONS`, `FMT_USE_FLOAT128`, `FMT_HEADER_ONLY`.
  - Core storage/output types: `basic_memory_buffer`, `memory_buffer`, `writer`, `string_buffer`, `generic_context`, `loc_value`, `format_facet`.
  - Low-level numeric helpers: `uint128_fallback`, `umul128`, `count_digits`, `format_decimal`, `format_base2e`, `digit_grouping`.
  - Unicode helpers: `utf8_decode`, `for_each_codepoint`, `utf8_to_utf16`, `to_utf8`.
  - Float pipeline: `dragonbox::*`, `basic_fp`, `bigint`, `format_dragon`, `format_hexfloat`, `format_float`, `write_float`.
  - Public customization/entry points: `formatter<>` specializations, `FMT_STRING`, `system_error`, `format`, `format_to`, `formatted_size`, `to_string`.
- Dependencies: pulls `base.h`, standard library headers, optional `<bit>`, `<string_view>`, MSVC intrinsics, and optionally `format-inl.h`. Later headers in this vendor subtree depend directly on these definitions.
- Integration role: this is the formatting backbone for the vendored fmt subset. `os.h/.cc`, `ostream.h`, `printf.h`, and `ranges.h` all layer on top of its buffer model, parse/format contexts, `formatter` protocol, and exported helper APIs.
- Risks:
  - Behavior and binary surface change with compile flags/macros; inconsistent macro settings across translation units can create ODR/ABI problems.
  - Heavy template/header code increases compile cost and can affect binary size; `FMT_REDUCE_INT_INSTANTIATIONS` explicitly trades speed for size.
  - Low-level code is portability-sensitive: compiler intrinsics, endianness handling, manual UTF decoding, float formatting algorithms, and no-exception fallbacks.
  - Locale/RTTI/`__float128`/header-only branches materially change code paths.
- Study notes: read this in layers: buffers/output iterators, integer formatting, Unicode/string escaping, float formatting, then argument dispatch and public APIs. The main control path is parse specs -> select `write` overload -> reserve buffer -> specialized numeric/string formatter.

## `sources/babeltrace/src/cpp-common/vendor/fmt/os.cc`
- Purpose: OS-facing implementation for the optional fmt file/descriptor/Windows-error utilities declared in `os.h`.
- Important symbols/config:
  - Platform-dependent `rwresult` and `convert_rwcount`.
  - Windows-only `detail::system_message`, `detail::utf8_system_category`, `system_category()`, `vwindows_error`, `report_windows_error`.
  - `buffered_file` lifecycle: constructor, destructor, `close()`, `descriptor()`.
  - `file` lifecycle and I/O: constructor, destructor, `close()`, `size()`, `read()`, `write()`, `dup()`, `dup2()`, `fdopen()`, and Windows `open_windows_file`.
  - `pipe`, `getpagesize()`, and `ostream` buffer growth/flush ownership.
- Dependencies: `os.h` plus `<sys/stat.h>`, `<unistd.h>` or Windows headers, and the formatting/core error helpers from `format.h`.
- Integration role: bridges fmt’s pure formatting layer to OS resources. It supplies the actual file-descriptor, buffered-file, pipe, and Windows message behavior used by clients that include `fmt/os.h`.
- Risks:
  - Platform branching is dense; Windows and POSIX paths differ substantially, especially filename encoding and descriptor APIs.
  - Destructors report errors instead of throwing; callers must not expect hard failure on cleanup.
  - `FMT_RETRY` handles `EINTR` for some operations but intentionally not `close`, `dup`, `fdopen`, or `pipe`; this is deliberate and easy to break if edited casually.
  - `ostream` owns a raw heap buffer and relies on `flush()`/`delete[]` ordering.
- Study notes: pair this with `os.h`; most semantics are simple RAII wrappers around C/POSIX/Win32 calls, with fmt formatting only used for error construction and console-message conversion.

## `sources/babeltrace/src/cpp-common/vendor/fmt/os.h`
- Purpose: declarations and small inline wrappers for optional OS/file functionality on top of fmt.
- Important symbols/config:
  - Feature gates: `FMT_USE_FCNTL`, `FMT_POSIX`, `FMT_SYSTEM`, `FMT_POSIX_CALL`, `FMT_RETRY`.
  - String adapters for C APIs: `basic_cstring_view`, `cstring_view`, `wcstring_view`.
  - Windows error API: `system_category`, `vwindows_error`, `windows_error`, `report_windows_error`.
  - File abstractions: `buffered_file`, `file`, `pipe`, `ostream`, `output_file`.
  - Tunables: `detail::ostream_params`, `buffer_size`.
- Dependencies: includes `format.h`, errno/stdio/system_error, optional `fcntl.h`, optional `xlocale.h`, and platform macros from Windows/UWP headers.
- Integration role: public interface for `os.cc`. It extends fmt from string formatting into file and low-level output operations without exposing raw OS calls directly to callers.
- Risks:
  - Public behavior depends on `FMT_USE_FCNTL`; consumers may see classes disappear on unsupported targets.
  - `FMT_SYSTEM`/`FMT_POSIX_CALL` allow test-time interception; changing them changes call sites globally.
  - `file` move assignment can throw because it closes the previous fd first.
  - Windows and MinGW behavior diverge in several API paths.
- Study notes: this header is mostly API surface and portability macros. The most important thing to track is which operations are inline wrappers versus implemented in `os.cc`.

## `sources/babeltrace/src/cpp-common/vendor/fmt/ostream.h`
- Purpose: adds `std::ostream` integration and an `ostream`-based formatter path for types that only define `operator<<`.
- Important symbols/config:
  - `detail::file_access` and `get_file` hack for extracting `FILE*` from implementation-specific stream buffers.
  - `detail::write_buffer` for chunked stream writes.
  - `basic_ostream_formatter` / `ostream_formatter`.
  - `detail::streamed_view` and `streamed()` helper.
  - `vprint(std::ostream&, ...)`, `print(std::ostream&, ...)`, `println(std::ostream&, ...)`.
- Dependencies: `chrono.h` for `formatbuf`, `format.h` transitively, `<fstream>`, and Windows/libstdc++ implementation headers when needed.
- Integration role: adapts fmt output to C++ iostreams and lets non-fmt-aware types participate by streaming into a temporary buffer, then formatting that buffer as a string.
- Risks:
  - Uses implementation-specific/private STL details on MSVC and libstdc++ Windows paths to detect console `FILE*`; fragile across STL updates.
  - RTTI is required for the dynamic-cast console optimization path.
  - `basic_ostream_formatter` creates a temporary `std::basic_ostream` and uses exception-enabled stream output, so formatter behavior depends on `operator<<`.
- Study notes: separate the two concerns here: formatting via `operator<<` (`streamed`, `basic_ostream_formatter`) and optimized printing to real `std::ostream`s (`vprint`/console fast path).

## `sources/babeltrace/src/cpp-common/vendor/fmt/printf.h`
- Purpose: implements a printf-compatible formatting layer on top of fmt’s argument and output machinery.
- Important symbols/config:
  - `basic_printf_context`, `printf_context`, `wprintf_context`, `printf_args`.
  - Parsing helpers: `parse_flags`, `parse_header`, `parse_printf_presentation_type`.
  - Argument adaptation: `arg_converter`, `char_converter`, `printf_width_handler`, `printf_precision_handler`, `is_zero_int`, `get_cstring`.
  - Formatting visitor: `printf_arg_formatter`.
  - Public APIs: `make_printf_args`, `vsprintf`, `sprintf`, `vfprintf`, `fprintf`, `printf`.
- Dependencies: `format.h`, plus `<algorithm>` and `<limits>`.
- Integration role: legacy compatibility shim. It reuses fmt buffers, argument storage, and `detail::write` overloads, but parses `%`-style specs and performs C `printf` width/precision/length conversions first.
- Risks:
  - Semantics intentionally differ from platform `printf` in some UB-adjacent cases; this file documents at least one long-long sign-extension difference.
  - Many implicit integer conversions depend on length modifiers and target specifier; edits here can silently corrupt formatting.
  - Null string/pointer handling is custom (`(null)`, `(nil)`), not delegated to libc.
- Study notes: follow the main loop in `detail::vprintf`: scan literal text, parse one `%` spec, normalize/convert the argument, map to fmt `presentation_type`, then visit with `printf_arg_formatter`.

## `sources/babeltrace/src/cpp-common/vendor/fmt/ranges.h`
- Purpose: adds generic formatting for ranges, tuples, maps, sets, strings, joins, and container adaptors.
- Important symbols/config:
  - `range_format` enum.
  - Range/tuple detection traits: `is_map`, `is_set`, `is_range_`, `is_tuple_like_`, `is_tuple_formattable_`, `range_format_kind`.
  - Generic traversal helpers: `range_begin/end`, `for_each`, `for_each2`, index-sequence fallbacks.
  - Formatting types: `range_formatter`, tuple `formatter`, map `formatter`, string/debug-string range `formatter`.
  - Join helpers: `join_view`, `tuple_join_view`, `join(...)`.
  - Container adaptor support via `detail::is_container_adaptor_like` and `detail::all`.
- Dependencies: `format.h` and standard iterator/tuple/type-trait utilities.
- Integration role: extends fmt’s `formatter<>` specialization model so STL-like containers and tuples can format automatically without per-type formatter code.
- Risks:
  - Trait-based detection is broad and can match surprising user types.
  - Formatting behavior for char ranges is special-cased as string/debug-string, so element-type changes alter output shape.
  - `join_view` iterator lifetime follows the source range; formatting a join of temporaries can be dangerous if the view outlives them.
  - `FMT_TUPLE_JOIN_SPECIFIERS` is experimental and disabled by default.
- Study notes: the key design split is by `range_format_kind`: sequence/set, map, string/debug_string, or disabled. Start there, then inspect the corresponding `formatter<>` specialization.
