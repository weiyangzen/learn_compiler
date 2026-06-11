## `sources/lttng-tools/src/vendor/argpar/argpar.c`
Purpose: C implementation of a small iterator-based command-line parser. It turns `argv` entries into heap-allocated item objects (`option` or `non-option`) and reports structured parse errors.

Important symbols/configuration:
- `ARGPAR_HIDDEN` hides symbols when vendored into shared libraries on non-Windows platforms.
- `argpar_iter` stores immutable user inputs (`argc`, `argv`, descriptors) plus parser state: current index `i`, `non_opt_index`, short-option group cursor `short_opt_group_ch`, and reusable `tmp_buf` for long-option name extraction.
- Item/error constructors: `create_opt_item`, `create_non_opt_item`, `set_error`.
- Core parsing helpers: `find_descr`, `parse_short_opt_group`, `parse_long_opt`, `parse_orig_arg_opt`.
- Public API implementation: `argpar_iter_create/destroy`, `argpar_iter_next`, `argpar_iter_ingested_orig_args`, item/error accessors and destructors.

Dependencies:
- Standard C memory/string/assert facilities.
- Public ABI/types from `argpar.h`.
- Uses `strdup`, so portability depends on libc support or equivalent declaration environment.

Integration role:
- This is the actual parser engine behind the public C API and, indirectly, the C++ wrapper.
- Descriptor lookup is linear over the sentinel-terminated descriptor array, preserving duplicate descriptors by returning the first match.
- Parsing preserves original argument order and distinguishes consumed `argv` count from emitted item count.

Risks:
- `argpar_iter_next()` treats `"--"` as a non-option item, not as an end-of-options marker; callers must not assume POSIX `getopt` semantics.
- `parse_long_opt()` grows `tmp_buf` by doubling `size`; if initial size assumptions ever change to zero, growth logic would break.
- API is allocation-heavy: each emitted item and each error object is heap-allocated.
- Missing-argument behavior differs slightly between short and long options: empty attached short arg (`-o`) is rejected when attached form is used, while `-o ''` via separate argv is accepted.

Study notes:
- The short-option group state machine is the key behavior to understand: grouped flags are emitted one at a time across repeated `argpar_iter_next()` calls.
- `orig_index` on errors is assigned in `argpar_iter_next()` after helper failure, not inside helper routines.
- Non-option items borrow `argv` strings; option items copy their argument strings.

## `sources/lttng-tools/src/vendor/argpar/argpar.h`
Purpose: Public C API and documentation for the vendored `argpar` library.

Important symbols/configuration:
- Defines opaque types: `argpar_item_t`, `argpar_error_t`, `argpar_iter_t`.
- Descriptor ABI: `argpar_opt_descr_t { id, short_name, long_name, with_arg }` plus `ARGPAR_OPT_DESCR_SENTINEL`.
- Item enums/accessors: `argpar_item_type_t`, `argpar_item_*`.
- Error enums/accessors: `argpar_error_type_t`, `argpar_error_*`.
- Iterator contract: `argpar_iter_create`, `argpar_iter_next`, `argpar_iter_ingested_orig_args`.
- `ARGPAR_NOEXCEPT` adds C++ `noexcept` where supported.
- `ARGPAR_ITEM_DESTROY_AND_RESET` is a convenience macro with ownership-reset semantics.

Dependencies:
- Standard `stdbool.h` and `stddef.h`.
- C++ compatibility via `extern "C"` and `ARGPAR_NOEXCEPT`.

Integration role:
- Serves as the stable C boundary consumed by the `.c` implementation and the C++ wrapper in `argpar.hpp`.
- The Doxygen comments define intended semantics, especially descriptor lifetime, ownership rules, and iteration behavior.

Risks:
- API requires caller discipline on lifetimes: `argv` and descriptor array must outlive iterator, emitted items, and errors.
- `argc > 0` is documented as a precondition even though the implementation mostly relies on caller correctness rather than runtime validation.
- The docs explicitly note no generic escape for option-like non-option strings except changing the path spelling (for example `./--component`).

Study notes:
- The header is unusually detailed; most observable behavior is specified here rather than hidden in implementation.
- `argpar_iter_ingested_orig_args()` is important for consumers that need to resume their own parsing after partial consumption.

## `sources/lttng-tools/src/vendor/argpar/argpar.hpp`
Purpose: Thin C++ RAII/exception wrapper over the C `argpar` API.

Important symbols/configuration:
- Exception hierarchy: `Error`, `UnknownOptError`, `OptArgError`, `MissingOptArgumentError`, `UnexpectedOptArgumentError`.
- `OptArgErrorDescr` bundles descriptor reference plus `isShort` flag.
- `Item` owns a parsed `argpar_item_t` via `unique_ptr`; `OptItemView` and `NonOptItemView` expose typed accessors without copying.
- `Iter<OptionalItemT>` adapts `argpar_iter_next()` into `next()` that returns an optional-like type or throws typed exceptions / `std::bad_alloc`.

Dependencies:
- C++ standard library: `exception`, `memory`, `cstdlib`.
- C layer via `argpar.h`.

Integration role:
- Bridges C ownership/error conventions into idiomatic C++.
- The template contract on `OptionalItemT` lets downstream code use `std::optional<Item>`-style wrappers without hard-coding one concrete optional type.

Risks:
- `Item::asOpt()` / `asNonOpt()` do not perform runtime type checks; misuse relies on caller honoring `type()`.
- Exception-driven control flow means C++ callers must be built with exceptions enabled and treat parser errors as throws, unlike the C API’s status returns.
- `Iter::next()` stores raw pointers returned by C API immediately into owning `unique_ptr`; correctness depends on the C API always returning heap-allocated objects on success/error.

Study notes:
- The wrapper is intentionally minimal: almost all parsing semantics remain in C.
- `Error` stores the underlying C error object directly, so accessor methods still call C functions instead of duplicating logic.

## `sources/lttng-tools/src/vendor/fmt/Makefile.am`
Purpose: Automake fragment defining how the vendored `fmt` library is built within `lttng-tools`.

Important symbols/configuration:
- `noinst_LTLIBRARIES = libfmt.la`: build a libtool library for internal use, not installation.
- `libfmt_la_SOURCES` lists header-heavy source set plus compiled translation units `format.cc` and `os.cc`.
- `libfmt_la_CXXFLAGS = $(AM_CXXFLAGS)` inherits project-wide C++ flags.
- `EXTRA_DIST = fmt.cc` distributes an extra file not listed in the library sources.

Dependencies:
- Automake/libtool build system.
- The vendored `fmt` source files listed here.

Integration role:
- Encapsulates `fmt` as an internal vendored dependency rather than a system-installed library.
- Source list shows this vendoring includes both header-only-facing APIs and compiled implementation units.

Risks:
- `fmt.cc` appears in `EXTRA_DIST` but not `libfmt_la_SOURCES`; that suggests packaging compatibility or legacy source layout that can confuse maintainers if they expect it to be compiled.
- ABI and warning behavior depend entirely on project-level `AM_CXXFLAGS`; this file does not pin feature macros locally.

Study notes:
- This file is the build-system anchor for the rest of the visible `fmt` headers.
- `noinst_` indicates consumers are internal to the repository build, reducing external ABI obligations.

## `sources/lttng-tools/src/vendor/fmt/args.h`
Purpose: Implements dynamic runtime argument storage for `fmt`, especially for type-erased formatting APIs such as `vformat`.

Important symbols/configuration:
- `detail::dynamic_arg_list`: singly linked heap storage for copied arguments whose addresses must remain stable.
- `detail::node` / `typed_node<T>`: polymorphic storage nodes; comment notes MSVC and clang warning workarounds.
- `dynamic_format_arg_store<Context>`: main container holding contiguous `basic_format_arg<Context>` plus separate named-argument metadata.
- `need_copy<T>` and `stored_type<T>` decide when arguments must be owned vs referenced.

Dependencies:
- STL containers and smart pointers.
- Heavy dependence on `format.h`/base fmt types such as `basic_format_arg`, `named_arg_info`, `detail::make_arg`.

Integration role:
- Supports building `basic_format_args` dynamically at runtime instead of via compile-time parameter packs.
- Handles named arguments by reserving slot 0 in `data_` for `named_args` metadata when needed.

Risks:
- Reference lifetime remains caller-sensitive for `std::reference_wrapper` and types classified as non-copied.
- The mixed storage model is subtle: `data_` can reallocate safely because non-inline payloads live in `dynamic_args_`, but named-arg metadata pointer in `data_[0]` must be refreshed after `named_info_` growth, which this code does manually.
- `clear()` reconstructs `dynamic_arg_list`; anything holding references into prior dynamic storage becomes invalid.

Study notes:
- The distinction between copied strings/custom values and directly referenced trivial arguments is central to safe use.
- Named arguments are more expensive and alter the layout of `data_`, which matters when reading lower-level fmt internals.

## `sources/lttng-tools/src/vendor/fmt/base.h`
Purpose: Core `fmt` infrastructure for char/UTF-8 formatting: feature detection, type mapping, argument erasure, parse context, format-string checking, output buffers, and top-level formatting/printing APIs.

Important symbols/configuration:
- Version/config macros: `FMT_VERSION 110002`, compiler/library detection, `FMT_USE_CONSTEXPR`, `FMT_USE_CONSTEVAL`, `FMT_EXCEPTIONS`, `FMT_API`, `FMT_HEADER_ONLY`, `FMT_UNICODE`.
- Namespace/versioning: `fmt::v11`.
- Core public types: `basic_string_view`, `basic_format_parse_context`, `basic_format_arg`, `basic_format_args`, `context`, `formatter`, `format_string`, `format_args`.
- Internal engines:
  - `detail::arg_mapper` maps user types into supported formatting categories.
  - `detail::value<Context>` is the union-backed erased storage.
  - `detail::format_arg_store` packs arguments and named-arg metadata.
  - `detail::parse_format_string` and `parse_format_specs` implement format grammar parsing and compile-time validation.
  - Buffer abstractions (`buffer`, `iterator_buffer`, `counting_buffer`) underpin output without hard dependency on iostreams.
- Public APIs here include `format_to`, `format_to_n`, `formatted_size`, `print`, `println`, and `make_format_args`.

Dependencies:
- Standard headers for types, C strings, FILE I/O, traits, and optional compiler builtins.
- Other fmt headers depend on this as the foundational layer.

Integration role:
- This is the ABI and metaprogramming center of the vendored fmt library.
- Other headers (`args.h`, `chrono.h`, `color.h`) extend this machinery with specialized formatters and utilities.

Risks:
- Very macro- and compiler-feature-heavy; behavior can vary significantly with toolchain, language mode, exceptions, RTTI, visibility, and Unicode flags.
- Many APIs rely on subtle lifetime rules: `make_format_args` stores references, not owned copies.
- Named-argument lookup in `basic_format_args::get_id` is linear.
- Compile-time format checking depends on modern C++ support; some named-arg checks degrade when C++20 nontype template args are unavailable.

Study notes:
- The most useful reading path is: `basic_format_string` -> `make_format_args` -> `basic_format_args` -> `detail::vformat_to`.
- `detail::arg_mapper` and `mapped_type_constant` explain most “why does this type format / not format?” questions.
- Output performance work is concentrated in the buffer and packed-argument machinery.

## `sources/lttng-tools/src/vendor/fmt/chrono.h`
Purpose: Adds `fmt` formatting support for `std::chrono` durations/time points and `std::tm`, including locale-aware and `strftime`-like chrono format strings.

Important symbols/configuration:
- Feature toggles: `FMT_USE_LOCAL_TIME`, `FMT_USE_UTC_TIME`, `FMT_USE_TZSET`, `FMT_SAFE_DURATION_CAST`.
- `safe_duration_cast` namespace implements overflow-aware duration conversions for integral/integral and float/float cases.
- Thread-safe-ish time conversion wrappers: `localtime`, `gmtime`.
- Formatting internals:
  - `parse_chrono_format` parses chrono/`put_time` directives.
  - `tm_writer` renders calendar/time fields, locale fallbacks, timezone fields, subseconds.
  - `chrono_formatter` renders durations using parsed directives or default unit formatting.
- Public formatter specializations for `weekday`, `day`, `month`, `year`, `year_month_day`, `std::chrono::duration`, `system_clock::time_point`, `local_time`, `utc_clock::time_point`, and `std::tm`.

Dependencies:
- Standard chrono, locale, time, ostream, algorithm, iterator.
- Built on `format.h`/`base.h` internals such as buffers, parse context, and generic format specs.

Integration role:
- Extends core fmt formatting into date/time domains while reusing the same parse and buffer infrastructure.
- Provides portability fallbacks for platforms lacking newer chrono calendar types or thread-safe time APIs.

Risks:
- Timezone/name support is platform- and libc-dependent; fallback branches differ between Windows, UCRT, and POSIX-like systems.
- Locale-sensitive encoding paths use deprecated `std::codecvt` facilities and multiple platform conditionals.
- Duration conversions can still fall back to regular `duration_cast` for mixed integer/float representations.
- `chrono_formatter` has many NaN/Inf branches for floating durations; behavior is defined here, not delegated to generic formatting.

Study notes:
- Two separate formatting models coexist:
  - `std::tm`/calendar-like types through `tm_writer`.
  - raw durations through `chrono_formatter`.
- The default `system_clock::time_point` formatter uses `"%F %T"` and handles subseconds manually.
- Much of the file is portability glue around otherwise standard chrono formatting.

## `sources/lttng-tools/src/vendor/fmt/color.h`
Purpose: Adds ANSI color/emphasis styling to `fmt` formatting and printing.

Important symbols/configuration:
- Enumerations: `color` (CSS-like RGB names), `terminal_color` (8/16-color terminal palette), `emphasis` (bold, italic, underline, etc.).
- `rgb` packs 24-bit color.
- `detail::color_type` is a tagged union over RGB vs terminal color.
- `text_style` composes optional foreground/background plus emphasis and supports `operator|`.
- Styling helpers: `fg(...)`, `bg(...)`, `styled(...)`.
- Escape generation: `detail::ansi_color_escape`, `make_foreground_color`, `make_background_color`, `make_emphasis`, `reset_color`.
- Public styled formatting/printing overloads and `formatter<detail::styled_arg<T>, Char>`.

Dependencies:
- Only includes `format.h`, then relies on fmt core buffer/output facilities.

Integration role:
- Extends fmt’s formatting pipeline by injecting ANSI escape sequences before/after normal formatting.
- Works both as top-level styled `print/format` overloads and as per-argument styling via `styled(...)`.

Risks:
- ANSI escapes are always emitted; no terminal capability detection or Windows console adaptation is visible here.
- `text_style::operator|=` rejects OR-ing terminal colors once a foreground/background is already set unless both are RGB, via `report_error`.
- Styling reset is unconditional after styled output, which is correct for isolated writes but can interfere with intentionally nested/manual escape handling outside fmt.

Study notes:
- `styled_arg` integrates cleanly with normal formatter dispatch, so styling is layered rather than duplicating format logic.
- The split between truecolor RGB and terminal palette handling lives entirely in `ansi_color_escape`.
