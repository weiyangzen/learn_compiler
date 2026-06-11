## `sources/lttng-tools/src/vendor/fmt/std.h`
- Purpose: extends vendored `fmt` with `formatter<>` specializations for standard-library types including `std::filesystem::path`, `std::bitset`, `std::thread::id`, `std::optional`, `std::expected`, `std::source_location`, `std::variant`, `std::error_code`, exceptions, atomic types, and `std::complex`.
- Important symbols/config: feature gates use `FMT_CPLUSPLUS`, `FMT_HAS_INCLUDE`, `FMT_CPP_LIB_FILESYSTEM`, `FMT_CPP_LIB_VARIANT`, `FMT_USE_RTTI`, and `__cpp_lib_*`; notable helpers are `detail::get_path_string`, `write_escaped_path`, `write_escaped_alternative`, `write_demangled_name`, and wrapper class `fmt::path`.
- Dependencies/integration/risk: tightly coupled to internal `fmt` APIs from `format.h`/`ostream.h` and libc++/libstdc++ feature macros; behavior changes with platform RTTI/demangling and library availability, so portability and output stability are the main study points.

## `sources/lttng-tools/src/vendor/fmt/xchar.h`
- Purpose: adds wide/exotic character support to vendored `fmt`, including `wchar_t`, `char16_t`, `char32_t`, optional `char8_t`, wide-format aliases, join helpers, locale-aware formatting, printing, and colored wide-text formatting.
- Important symbols/config: aliases like `wstring_view`, `wformat_context`, `wformat_args`, `wmemory_buffer`; templates route through `detail::format_string_char_t`, `is_exotic_char`, and locale-aware `vformat`/`format_to`; `runtime()` handles dynamic wide format strings.
- Dependencies/integration/risk: depends on `color.h`, `format.h`, `ranges.h`, `<cwchar>`, optional `<locale>`; this is an API bridge layer over core `fmt`, and main risks are template overload complexity, locale facet dependence, and differing support for non-`char` code units across compilers.

## `sources/lttng-tools/src/vendor/mint.hpp`
- Purpose: header-only parser that converts lightweight inline markup like `[!r]...[/]` into ANSI SGR terminal escape sequences, or strips tags when emission is disabled.
- Important symbols/config: `mint::internal::Parser` does all parsing with a fixed `Stack` of 5 frames, `StackFrame` stores inherited style flags/colors, `hasTerminalSupport()` caches TTY/`TERM` checks via `std::call_once`, and public API is `mint()`, `escape()`, `escapeAnsi()`, plus `enum class When`.
- Dependencies/integration/risk: Linux-/POSIX-oriented via `isatty`, `fstat`, `STDOUT_FILENO`, `sys/stat.h`, `unistd.h`; integration role is presentation-only string post-processing. Main risks are shallow maximum nesting, strict parser errors on malformed tags/escapes, and simplistic ANSI stripping that removes any `ESC[`...`m` sequence without deeper validation.

## `sources/lttng-tools/src/vendor/msgpack/Makefile.am`
- Purpose: Automake manifest for building the vendored MessagePack C subset as private libtool archive `libmsgpack.la`.
- Important symbols/config: `AM_CPPFLAGS = -I$(top_srcdir)/src` exposes LTTng headers; `AM_CFLAGS += -fvisibility=hidden` reduces exported ELF visibility; `noinst_LTLIBRARIES` keeps the library internal to the build.
- Dependencies/integration/risk: source list defines the exact vendored surface compiled into `lttng-tools`; ABI visibility and inclusion path are controlled here, so changes can affect symbol export and build composition even when code is untouched.

## `sources/lttng-tools/src/vendor/msgpack/fbuffer.h`
- Purpose: `FILE *` write adaptor for the msgpack packer callback interface.
- Important symbols/config: single inline function `msgpack_fbuffer_write(void *data, const char *buf, size_t len)` writes one block with `fwrite` and returns `0`/`-1`.
- Dependencies/integration/risk: depends only on stdio/assert; it plugs a `FILE *` sink into `msgpack_packer`. Risk is minimal but callback assumes `data` is a valid `FILE *` and does no retry/partial-write handling beyond `fwrite(...,1,...)`.

## `sources/lttng-tools/src/vendor/msgpack/gcc_atomic.h`
- Purpose: C declarations for fallback atomic increment/decrement helpers used on older GCC toolchains.
- Important symbols/config: defines `_msgpack_atomic_counter_t` and declares `_msgpack_sync_decr_and_fetch` / `_msgpack_sync_incr_and_fetch`.
- Dependencies/integration/risk: included conditionally from `sysdep.h` when compiler builtins are unavailable; correctness depends on an external implementation not shown here, so link availability is the main study point.

## `sources/lttng-tools/src/vendor/msgpack/lttng-config.h`
- Purpose: LTTng-specific config shim that derives msgpack endianness macros from project endian compatibility headers.
- Important symbols/config: includes `<common/compat/endian.hpp>` and sets `MSGPACK_ENDIAN_LITTLE_BYTE` / `MSGPACK_ENDIAN_BIG_BYTE` from `BYTE_ORDER`.
- Dependencies/integration/risk: this file is what binds generic msgpack code to LTTng’s endian abstraction; if `BYTE_ORDER` values or include ordering change, all pack/unpack byte-order helpers are affected.

## `sources/lttng-tools/src/vendor/msgpack/msgpack.h`
- Purpose: umbrella header exporting the public vendored msgpack C API surface.
- Important symbols/config: re-exports `util.h`, `object.h`, `zone.h`, `pack.h`, `unpack.h`, `sbuffer.h`, `vrefbuffer.h`, and `version.h`.
- Dependencies/integration/risk: no logic; integration role is stable include entrypoint. Risk is mostly include-path consistency because it hardcodes `vendor/msgpack/...` includes.

## `sources/lttng-tools/src/vendor/msgpack/object.h`
- Purpose: defines dynamically typed MessagePack object model used by pack/unpack and higher-level consumers.
- Important symbols/config: `msgpack_object_type`, container structs (`msgpack_object_array`, `msgpack_object_map`), scalar/string/bin/ext wrappers, `msgpack_object_union`, `msgpack_object`, `msgpack_object_kv`, and APIs `msgpack_object_print`, `msgpack_object_print_buffer`, `msgpack_object_equal`.
- Dependencies/integration/risk: depends on `zone.h` and `FILE`; this is central ABI-facing layout for decoded data. Risks are union-based interpretation and representation split between positive/negative integer types rather than a single numeric variant.

## `sources/lttng-tools/src/vendor/msgpack/objectc.c`
- Purpose: implements object serialization, human-readable printing, buffer printing, and deep equality for `msgpack_object`.
- Important symbols/config: `msgpack_pack_object` recursively serializes by type; `msgpack_object_print` and `_print_buffer` render text forms; macro `MSGPACK_CHECKED_CALL` manages bounded string building; `msgpack_object_equal` recursively compares arrays/maps/content.
- Dependencies/integration/risk: depends on `pack.h`, C stdio/string/ctype, and integer format macros. Important integration point is recursive traversal of decoded objects. Risks include recursion depth, float equality using exact `==`, and buffer printing returning `0` on truncation/error rather than a richer status.

## `sources/lttng-tools/src/vendor/msgpack/pack.h`
- Purpose: public serializer API defining `msgpack_packer` and inline packing entrypoints for scalars, containers, binary/string/ext payloads, and timestamps.
- Important symbols/config: callback typedef `msgpack_packer_write`, struct `msgpack_packer`, constructor/destructor helpers, `msgpack_pack_*` declarations, and macro bridge into `pack_template.h` via `msgpack_pack_inline_func`, `msgpack_pack_user`, `msgpack_pack_append_buffer`.
- Dependencies/integration/risk: depends on `pack_define.h`, `object.h`, `timestamp.h`; the actual wire encoding is generated by the included template. Since many functions are `static inline`, ABI is mostly header-distributed and compiler-dependent.

## `sources/lttng-tools/src/vendor/msgpack/pack_define.h`
- Purpose: minimal pre-template include wrapper for packing support.
- Important symbols/config: pulls in `vendor/msgpack/sysdep.h`, `<limits.h>`, and `<string.h>`.
- Dependencies/integration/risk: no runtime logic; it exists to centralize prerequisites for `pack_template.h`. Risk is only transitive configuration sensitivity.

## `sources/lttng-tools/src/vendor/msgpack/pack_template.h`
- Purpose: core wire-encoding implementation for MessagePack packing, instantiated through macros from `pack.h`.
- Important symbols/config: endian-sensitive `TAKE8_*` macros, integer encoding macros `msgpack_pack_real_*`, inline packers for numeric types, strings/bin/ext, container headers, and timestamp ext encoding logic in `msgpack_pack_timestamp`.
- Dependencies/integration/risk: depends on `_msgpack_store{16,32,64}` from `sysdep.h` and `MSGPACK_ENDIAN_*` from `lttng-config.h`; this is binary-format-critical code. Main risks are macro complexity, architecture-specific float/double handling, and any mismatch between compile-time type-size assumptions and actual platform ABI.

## `sources/lttng-tools/src/vendor/msgpack/sbuffer.h`
- Purpose: simple growable contiguous memory sink for the packer API.
- Important symbols/config: `msgpack_sbuffer` tracks `size`, `data`, `alloc`; inline lifecycle helpers plus `msgpack_sbuffer_write`, `release`, and `clear`; default initial capacity is `MSGPACK_SBUFFER_INIT_SIZE` = 8192.
- Dependencies/integration/risk: integrates as a serialization target for contiguous output buffers. Risks are reallocation growth overflow handling and ownership transfer via `release()` requiring caller-managed `free()`.

## `sources/lttng-tools/src/vendor/msgpack/sysdep.h`
- Purpose: platform abstraction layer for integer types, endianness conversion, atomic-counter support, export macros, and compiler compatibility.
- Important symbols/config: `MSGPACK_DLLEXPORT`, `_msgpack_atomic_counter_t`, `_msgpack_sync_*`, `_msgpack_be{16,32,64}`, `_msgpack_load{16,32,64}`, `_msgpack_store{16,32,64}`, Windows/MSVC compatibility typedefs/macros, and inclusion of `lttng-config.h`.
- Dependencies/integration/risk: this file is foundational for all pack/unpack binary correctness and portability. Risks are high because endian, atomic, and compiler branches are numerous and architecture-specific.

## `sources/lttng-tools/src/vendor/msgpack/timestamp.h`
- Purpose: defines msgpack timestamp representation and conversion from `msgpack_object` ext objects.
- Important symbols/config: `msgpack_timestamp { int64_t tv_sec; uint32_t tv_nsec; }` and inline `msgpack_object_to_timestamp()` decoding ext type `-1` with sizes 4, 8, or 12.
- Dependencies/integration/risk: uses `_msgpack_load32/64` and `msgpack_object` layout; integration role is MessagePack timestamp ext decoding. Risk is strict dependence on ext type/size conventions and no validation beyond those fields.

## `sources/lttng-tools/src/vendor/msgpack/unpack.c`
- Purpose: implements object construction callbacks, streaming unpacker lifecycle/buffer management, zone ownership handling, and one-shot unpack APIs.
- Important symbols/config: `unpack_user`, `template_callback_*` family, reference-count helpers over the unpack buffer, `msgpack_unpacker_*` APIs, and inclusion of `unpack_template.h` for the state machine.
- Dependencies/integration/risk: depends on `unpack.h`, `unpack_define.h`, `util.h`, atomics, and `msgpack_zone`; this is the main runtime glue from parser bytes to `msgpack_object`. Risks center on buffer/zone lifetime when objects reference input memory, stack-limited nesting delegated to the template, and complex ownership transitions in `flush_zone`/buffer expansion.

## `sources/lttng-tools/src/vendor/msgpack/unpack.h`
- Purpose: public deserializer API for one-shot and streaming MessagePack decoding.
- Important symbols/config: `msgpack_unpacked`, `msgpack_unpack_return`, `msgpack_unpacker` struct layout, initialization/destruction APIs, buffer reservation helpers, result-zone helpers, and inline accessors like `msgpack_unpacker_message_size()` / `parsed_size()`.
- Dependencies/integration/risk: depends on `zone.h` and `object.h`; callers interact directly with internal buffer pointers, so correct reserve/fill/consumed sequencing is required. The struct layout is also part of the practical ABI for C callers.

## `sources/lttng-tools/src/vendor/msgpack/unpack_define.h`
- Purpose: shared enums and constants for the unpack state machine template.
- Important symbols/config: `MSGPACK_EMBED_STACK_SIZE` default 32, `msgpack_unpack_state` values for header/trailing-byte parser states, and `msgpack_container_type` for array/map assembly.
- Dependencies/integration/risk: consumed by `unpack.c` and `unpack_template.h`; this fixes parser stack depth and state numbering, so changes directly affect parsing behavior and overflow limits.

## `sources/lttng-tools/src/vendor/msgpack/unpack_template.h`
- Purpose: macro-parameterized MessagePack parser/state machine used by `unpack.c`.
- Important symbols/config: defines stack/context structs, `_init`, `_data`, and `_execute`; uses macro helpers like `push_simple_value`, `again_fixed_trail`, `start_container`, and dispatches on MessagePack byte classes to build nested objects incrementally.
- Dependencies/integration/risk: depends on callbacks/macros supplied by the includer plus `_msgpack_load*`; this is binary-format-critical parsing logic. Risks are macro-heavy control flow, fixed embedded stack depth, and many fallthrough/goto paths that are efficient but harder to audit.

## `sources/lttng-tools/src/vendor/msgpack/util.h`
- Purpose: tiny utility header.
- Important symbols/config: defines `MSGPACK_UNUSED(a)` to silence unused-variable warnings.
- Dependencies/integration/risk: no standalone risk; it is used throughout the parser callbacks.

## `sources/lttng-tools/src/vendor/msgpack/version.c`
- Purpose: implements version query functions for the vendored msgpack library.
- Important symbols/config: `msgpack_version()`, `msgpack_version_major()`, `msgpack_version_minor()`, `msgpack_version_revision()` return macro-defined constants.
- Dependencies/integration/risk: depends on `msgpack.h`; low risk, but this is the only compiled source exposing version strings/ints.

## `sources/lttng-tools/src/vendor/msgpack/version.h`
- Purpose: declares version APIs and assembles the string form from numeric macros.
- Important symbols/config: function declarations plus `MSGPACK_VERSION_MAJOR/MINOR/REVISION` inclusion via `version_master.h`, `MSGPACK_VERSION_I`, and final `MSGPACK_VERSION`.
- Dependencies/integration/risk: lightweight API/config header; output is determined entirely by `version_master.h`.

## `sources/lttng-tools/src/vendor/msgpack/version_master.h`
- Purpose: source of truth for vendored msgpack semantic version numbers.
- Important symbols/config: sets major `4`, minor `0`, revision `0`.
- Dependencies/integration/risk: consumed by `version.h`; low risk but affects reported library identity.

## `sources/lttng-tools/src/vendor/msgpack/vrefbuffer.c`
- Purpose: implements a vectored/zero-copy packer sink that stores small copied chunks and large referenced buffers as `iovec` entries.
- Important symbols/config: `msgpack_vrefbuffer_init/destroy/clear`, `append_ref`, `append_copy`, `migrate`; internal chunk list backs copied data while `msgpack_iovec` array tracks emitted segments.
- Dependencies/integration/risk: integrates with packer callback for scatter/gather output. Risks are ownership/lifetime of externally referenced buffers, realloc growth paths, and the `migrate()` array-capacity condition being subtle enough to warrant close review.

## `sources/lttng-tools/src/vendor/msgpack/vrefbuffer.h`
- Purpose: public declarations and inline helpers for the vectored reference buffer sink.
- Important symbols/config: portable `msgpack_iovec` typedef, `msgpack_vrefbuffer` layout, defaults `MSGPACK_VREFBUFFER_REF_SIZE` and `MSGPACK_VREFBUFFER_CHUNK_SIZE`, inline writer choosing copy-vs-ref by `len < ref_size`, and vector accessors.
- Dependencies/integration/risk: depends on `zone.h` for export/types and platform `iovec` headers when available; caller must preserve referenced memory until vectors are consumed.

## `sources/lttng-tools/src/vendor/msgpack/zbuffer.h`
- Purpose: inline zlib-compressing output buffer that can be used as a msgpack packer sink.
- Important symbols/config: `msgpack_zbuffer` wraps `z_stream`, lifecycle helpers, `write`, `flush`, `reset`, `release_buffer`, and growth logic via `msgpack_zbuffer_expand`; default init size is 8192.
- Dependencies/integration/risk: depends on `zlib.h` and deflate APIs; integration role is compressed serialization output. Risks are zlib state management and ownership transfer after `release_buffer()`.

## `sources/lttng-tools/src/vendor/msgpack/zone.c`
- Purpose: implements msgpack memory pool allocation and finalizer management for decoded object graphs and attached resources.
- Important symbols/config: chunk-list init/clear/destroy, `msgpack_zone_malloc_expand`, finalizer array expansion/call/clear, `msgpack_zone_is_empty`, lifecycle functions, and `msgpack_zone_new/free`.
- Dependencies/integration/risk: paired with `zone.h` and used heavily by unpacking. Main risks are manual allocator/finalizer bookkeeping and LIFO finalizer semantics that matter for buffer reference lifetime.

## `sources/lttng-tools/src/vendor/msgpack/zone.h`
- Purpose: public memory-zone API and inline fast-path allocator used by the unpacker and possibly callers managing msgpack object lifetimes.
- Important symbols/config: `msgpack_zone`, chunk/finalizer structs, `MSGPACK_ZONE_CHUNK_SIZE`, alignment macro `MSGPACK_ZONE_ALIGN`, inline `msgpack_zone_malloc`, `msgpack_zone_malloc_no_align`, `msgpack_zone_push_finalizer`, and `msgpack_zone_swap`.
- Dependencies/integration/risk: depends on `sysdep.h`; this is the ownership backbone for decoded composite objects and finalizers. Risks are alignment-sensitive pointer arithmetic and the need for callers to understand that zones own memory en masse rather than per-object.
