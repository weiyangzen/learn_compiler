## `sources/babeltrace/src/common/assert.h`
- Purpose: defines Babeltrace-owned assertion macros instead of libc `assert()`, with an always-on path (`BT_ASSERT`) and a debug-only path (`BT_ASSERT_DBG`).
- Important symbols/configuration: `bt_common_assert_failed()` is the noreturn failure hook; `BT_ASSERT()` stringifies the condition with `G_STRINGIFY`; `BT_ASSERT_DBG()` compiles to `BT_USE_EXPR(_cond)` unless `BT_DEBUG_MODE` or `BT_DOXY` is set; `BT_ASSERT_DBG_FUNC` marks helper functions as debug-only.
- Dependencies/integration: depends on GLib and `common/macros.h`; all failure paths ultimately route to `bt_common_abort()` via the implementation of `bt_common_assert_failed()` elsewhere.
- Risks/study notes: `BT_ASSERT_DBG()` suppresses evaluation side effects in non-debug builds, so callers must not rely on assertion expressions doing work.

## `sources/babeltrace/src/common/common.c`
- Purpose: central C utility implementation for terminal colors, plugin/home paths, string/path helpers, LTTng live URL parsing, star-glob matching, custom formatting, file/string helpers, and process abort behavior.
- Important symbols/configuration: `bt_common_color_ctor()` is a constructor that precomputes ANSI code tables; behavior is influenced by `TERM`, `BABELTRACE_TERM_COLOR`, `BABELTRACE_TERM_COLOR_BRIGHT_MEANS_BOLD`, and `BABELTRACE_EXEC_ON_ABORT`; plugin paths are built from `BABELTRACE_PLUGINS_DIR`, `HOME`, and `/.local/lib/babeltrace2/plugins`.
- Dependencies/integration: pulls in GLib heavily (`GString`, `GPtrArray`, `g_spawn_command_line_sync`, string helpers), platform shims from `compat/*`, and logging via `logging/log.h`; many declarations are exported through `common/common.h`.
- Risks: several helpers require strict caller discipline: `bt_common_sep_digits()` needs extra buffer space, `bt_common_normalize_star_glob_pattern()` mutates in place, `bt_common_custom_vsnprintf()` aborts on unsupported/invalid format specifiers, and `bt_common_parse_lttng_live_url()` does only the grammar visible here.
- Study notes: the star-glob matcher is a manual backtracking matcher supporting only `*` plus escaped literals; path normalization is lexical only and explicitly does not resolve symlinks; color support is cached after first detection and requires both stdout and stderr to be real TTYs.

## `sources/babeltrace/src/common/common.h`
- Purpose: public/internal declaration hub for the common C utilities, plus many inline helpers for stringifying enums, fast `GString` appends, and clock-value conversion.
- Important symbols/configuration: declares terminal color API, LTTng live URL parser, plugin/path helpers, string helpers, globbing, `bt_common_custom_vsnprintf()`, `bt_common_append_file_content_to_g_string()`, and `bt_common_abort()`; defines `struct bt_common_color_codes`, `struct bt_common_lttng_live_url_parts`, `NS_PER_S_I/U`, and many enum-to-string inline functions.
- Dependencies/integration: depends on `babeltrace2/babeltrace.h`, `common/assert.h`, `common/func-status.h`, and `common/safe.h`; inline enum stringifiers directly bind this layer to the libbabeltrace2 ABI enums.
- Risks: header inlines abort on unexpected enum values, so callers must only pass valid API enums; `bt_common_clock_value_from_ns_from_origin()` is overflow-guarded but integer-only, so rounding is expected when frequency is not 1 GHz.
- Study notes: this header mixes stable utility declarations with performance-oriented inlines; some documented preconditions are stricter than the implementations shown here.

## `sources/babeltrace/src/common/func-status.h`
- Purpose: internal readability shim over `babeltrace2/func-status.h`.
- Important symbols/configuration: maps `__BT_FUNC_STATUS_*` constants to unprefixed internal aliases like `BT_FUNC_STATUS_OK`, `BT_FUNC_STATUS_AGAIN`, and `BT_FUNC_STATUS_OVERFLOW_ERROR`.
- Dependencies/integration: includes the public Babeltrace status header behind `__BT_IN_BABELTRACE_H`; used by `common/common.h` stringifiers and likely other internal status plumbing.
- Risks/study notes: no logic here, but it hard-couples internal code to the public status numeric set.

## `sources/babeltrace/src/common/list.h`
- Purpose: intrusive doubly linked list API patterned after Linux/glibc list helpers.
- Important symbols/configuration: `struct bt_list_head`, `BT_LIST_HEAD`, `BT_INIT_LIST_HEAD`, add/delete/move/replace/splice functions, `bt_list_entry`, and iteration macros including safe reverse/entry iteration.
- Dependencies/integration: standalone C utility; intended for internal container structs embedding `bt_list_head`.
- Risks: intrusive lists require correct embedding and lifetime management; `bt_list_del()` does not reinitialize removed nodes; macro iteration relies on GNU `__typeof__`; `bt_list_replace_init()` logic is subtle and worth validating before reuse.
- Study notes: deprecated for new C++ code, but still relevant for low-level C subsystems.

## `sources/babeltrace/src/common/macros.h`
- Purpose: small cross-cutting macro toolbox for export control, C/C++ interop, dev-mode compilation, diagnostics, and “use expression” suppression.
- Important symbols/configuration: `BT_EXTERN_C`, `BT_EXPORT`, `BT_NOEXCEPT`, `BT_IF_DEV_MODE`, `bt_g_array_index()` with debug bounds check, `BT_USE_EXPR{,2,3,4,5}`, and GCC/Clang diagnostic push/pop helpers.
- Dependencies/integration: `bt_g_array_index()` depends on `BT_ASSERT_DBG` and GLib’s `g_array_index`; many other headers include this file as foundational infrastructure.
- Risks/study notes: `BT_USE_EXPR` intentionally avoids evaluating expressions, so it is safe only for side-effect-free debug-only arguments; diagnostic pragmas are compiler-specific.

## `sources/babeltrace/src/common/mmap-align.h`
- Purpose: wraps `bt_mmap()`/`bt_munmap()` to support mappings whose file offsets are not page-size aligned.
- Important symbols/configuration: `struct mmap_align_data` stores both the real page-aligned mapping and the caller-facing adjusted pointer; `mmap_align()` aligns the offset down and extends the mapping length with `BT_ALIGN`; `munmap_align()` unmaps the real range.
- Dependencies/integration: depends on `common/align.h`, `compat/mman.h`, and `bt_common_get_page_size()`/`bt_mmap_get_offset_align_size()`.
- Risks: returned value is `MAP_FAILED` cast to `struct mmap_align_data *`; callers must unmap with `munmap_align()`, not `bt_munmap()` directly; overflow around `length + offset - page_aligned_offset` is not explicitly guarded here.
- Study notes: on Windows, offset alignment follows allocation granularity instead of page size through `bt_mmap_get_offset_align_size()`.

## `sources/babeltrace/src/common/object-struct.h`
- Purpose: defines the base object layout for Babeltrace internal/publicly exposed objects.
- Important symbols/configuration: `struct bt_object` holds `is_shared`, `ref_count`, `release_func`, `spec_release_func`, `parent_is_owner_listener_func`, and optional `parent`.
- Dependencies/integration: consumed by `common/object.h`; the “first member” requirement makes this an ABI/layout contract for derived objects.
- Risks/study notes: because inheritance is by C struct prefixing, any deviation from first-member placement breaks casts and refcount helpers.

## `sources/babeltrace/src/common/object.h`
- Purpose: inline reference-counting and parent-ownership framework built around `struct bt_object`.
- Important symbols/configuration: initialization helpers (`bt_object_init_*`), ref helpers (`bt_object_get_ref*`, `bt_object_put_ref*`), parent management (`bt_object_set_parent`, `bt_object_get_parent`), parent-aware release path (`bt_object_with_parent_release_func`), and convenience macros `BT_OBJECT_PUT_REF_AND_RESET`/`BT_OBJECT_MOVE_REF`.
- Dependencies/integration: depends on `common/assert.h`, `object-struct.h`, and optionally logging through `BT_LOGT` if defined by includers; forms the ownership model for many internal objects.
- Risks: all logic assumes shared objects have valid release callbacks; parented objects can be in a zero-ref state while still parent-owned, so resurrection/ref-transfer paths are delicate; not thread-safe.
- Study notes: `bt_object_get_ref_no_null_check()` increments the parent when reviving a zero-ref child with a parent, which is the key nuance of this ownership scheme.

## `sources/babeltrace/src/common/safe.h`
- Purpose: lightweight overflow-check helpers for integer add/multiply.
- Important symbols/configuration: `bt_safe_to_mul_int64`, `bt_safe_to_mul_uint64`, `bt_safe_to_add_int64`, and `bt_safe_to_add_uint64`.
- Dependencies/integration: used by `common/common.h` clock conversion and likely other arithmetic code paths.
- Risks: signed multiply/add checks are simplistic and only valid for the expected non-pathological ranges used here; there is no subtraction/division helper.
- Study notes: deprecated in favor of C++ safe-ops for new C++ code.

## `sources/babeltrace/src/common/uuid.c`
- Purpose: implements UUID generation, formatting, parsing, compare, and copy.
- Important symbols/configuration: `bt_uuid_generate()` uses GLib `GRand` and stamps RFC 4122 version 4 and variant bits; `bt_uuid_to_str()` formats with `BT_UUID_FMT`; `bt_uuid_from_str()` parses fixed-width textual UUIDs via `sscanf`.
- Dependencies/integration: depends on `common/uuid.h` and assertion macros; paired with the type/format macros in `uuid.h`.
- Risks: randomness quality is whatever `GRand` provides, not a cryptographic source; parser requires exact 36-character range and does not tolerate alternate UUID spellings.
- Study notes: `bt_uuid_from_str()` scans into a temporary buffer first to avoid partial writes on parse failure.

## `sources/babeltrace/src/common/uuid.h`
- Purpose: C UUID API and formatting contract.
- Important symbols/configuration: `BT_UUID_LEN`, `BT_UUID_STR_LEN`, `bt_uuid_t`, `BT_UUID_FMT`, `BT_UUID_FMT_VALUES`, and the five API functions for generate/parse/compare/copy.
- Dependencies/integration: used by `uuid.c` and by any subsystem needing portable UUID text/binary handling.
- Risks/study notes: `BT_UUID_FMT` is intended as a format fragment, so callers must pair it with `BT_UUID_FMT_VALUES(uuid)` exactly.

## `sources/babeltrace/src/common/version.h`
- Purpose: thin indirection header for version definitions.
- Important symbols/configuration: only includes `common/version.i`.
- Dependencies/integration: build-generated or separately maintained `version.i` is the real source of version constants/macros.
- Risks/study notes: this header is not independently meaningful without `version.i`, which is not visible here.

## `sources/babeltrace/src/compat/bitfield.h`
- Purpose: portable macro framework to read/write arbitrary-width bitfields at arbitrary bit offsets with explicit endianness handling.
- Important symbols/configuration: low-level shift/mask helpers (`_bt_*`), compile-time assertions, native/le/be read-write macros (`bt_bitfield_write*`, `bt_bitfield_read*`), and two’s-complement enforcement.
- Dependencies/integration: depends on `compat/limits.h` and `compat/endian.h`; this is binary-layout tooling for trace packet/event parsing and serialization.
- Risks: macro-heavy API has strict preconditions on widths/types, uses GNU `__typeof__`, and can be hard to debug; correctness depends on caller choosing a backing `type` large enough and a destination/source object with sufficient width.
- Study notes: the code explicitly emulates safe signed right-shift semantics if the compiler does not sign-extend.

## `sources/babeltrace/src/compat/compiler.h`
- Purpose: compatibility home for `container_of`.
- Important symbols/configuration: `container_of(ptr, type, member)` reconstructs the parent pointer from a member pointer using `offsetof` and GNU `__typeof__`.
- Dependencies/integration: useful for intrusive data structures and Linux-style patterns elsewhere in the tree.
- Risks/study notes: type safety is only as good as the passed member pointer; bad member/type pairs are undefined behavior.

## `sources/babeltrace/src/compat/endian.h`
- Purpose: cross-platform normalization of endian constants and byte-swap conversion macros.
- Important symbols/configuration: defines or forwards `LITTLE_ENDIAN`, `BIG_ENDIAN`, `BYTE_ORDER`, `FLOAT_WORD_ORDER`, and `htobe*`/`be*toh`/`le*toh` families across FreeBSD, Solaris, MinGW, Apple, and glibc-like environments.
- Dependencies/integration: foundational for binary parsing/writing helpers like `compat/bitfield.h`.
- Risks: heavy preprocessor branching means platform coverage must be maintained carefully; behavior on older glibc depends on `__USE_BSD`.
- Study notes: this is a portability header, not a runtime abstraction; the active macro set is fixed at compile time.

## `sources/babeltrace/src/compat/fcntl.h`
- Purpose: portable `posix_fallocate()` wrapper with native, Windows, and manual fallback implementations.
- Important symbols/configuration: `bt_posix_fallocate()` forwards to system `posix_fallocate` when available, uses Win32 file APIs on MinGW, or emulates allocation by read-rewrite plus zero-fill loops otherwise.
- Dependencies/integration: includes `common/common.h` for abort support on unrecoverable Windows pointer-restore failure.
- Risks: fallback path can be slow for large regions, may surface `EINTR` through `pread`/`pwrite`, and mutates file contents by rewriting existing bytes to force allocation.
- Study notes: the non-native fallback is about space reservation semantics, not sparse-file preservation.

## `sources/babeltrace/src/compat/limits.h`
- Purpose: portable limits definitions missing from some platforms.
- Important symbols/configuration: sets `BABELTRACE_HOST_NAME_MAX` from platform-specific sources and defines `PATH_MAX` as `4096` on GNU/Hurd.
- Dependencies/integration: used by path/home helpers and other low-level code needing consistent limits.
- Risks/study notes: values are compile-time fallbacks and may be conservative rather than exact runtime limits.

## `sources/babeltrace/src/compat/memstream.h`
- Purpose: portable `fmemopen()` wrapper with fallback through temporary files.
- Important symbols/configuration: `bt_fmemopen()` directly forwards if available; fallback supports only `"rb"` mode and materializes the buffer into a temp file, rewinding before return.
- Dependencies/integration: uses GLib temp-path helpers in fallback branches.
- Risks: fallback is read-only, incurs disk I/O, and leaks semantics of a real memory stream; temp-file creation/unlink behavior differs between MinGW and POSIX fallback code.
- Study notes: despite the name, the fallback is a file-backed emulation, not an in-memory stream.

## `sources/babeltrace/src/compat/mman.c`
- Purpose: Windows implementation of `bt_mmap()`, `bt_munmap()`, and mapping alignment-size query.
- Important symbols/configuration: `struct mmap_mapping` stores duplicated file and map handles plus log level; mappings are tracked in a global `GHashTable` protected by `mmap_mutex`; protection flags are translated with `map_prot_flags()`.
- Dependencies/integration: only builds on `__MINGW32__`; complements declarations in `compat/mman.h` and is consumed by `common/mmap-align.h`.
- Risks: global state plus mutex means process-wide bookkeeping must remain consistent; failure paths call `bt_common_abort()` on cleanup/mutex invariants; `bt_munmap()` depends on lookup in the hash table and ignores its `length` parameter.
- Study notes: Windows offset alignment is allocator granularity (`GetNativeSystemInfo().dwAllocationGranularity`), not page size.

## `sources/babeltrace/src/compat/mman.h`
- Purpose: portable mmap abstraction layer plus Windows constant definitions.
- Important symbols/configuration: defines POSIX-like `PROT_*` and `MAP_*` values on MinGW; exposes `bt_mmap`, `bt_munmap`, and `bt_mmap_get_offset_align_size`; non-Windows path is thin inline forwarding to system `mmap`/`munmap`.
- Dependencies/integration: used directly by `common/mmap-align.h` and any low-level mapping code.
- Risks/study notes: comment notes that some platforms reject read-only mappings extending past file size, which matters for callers assuming POSIX-like slack within a page.

## `sources/babeltrace/src/compat/socket.hpp`
- Purpose: C++ portable socket wrapper layer for initialization, send/recv/close, error reporting, and SIGPIPE-safe send.
- Important symbols/configuration: `bt_socket_init/fini`, `bt_socket_send/recv/close`, `BT_SOCKET` typedefs, `bt_socket_errormsg()`, and `bt_socket_send_nosigpipe()`; Windows path uses Winsock and logger-aware init errors.
- Dependencies/integration: includes `cpp-common/bt2c/logging.hpp`; POSIX path uses `errno`, `g_strerror`, and optionally signal masking when `MSG_NOSIGNAL` is unavailable.
- Risks: `bt_socket_send_nosigpipe()` has nontrivial signal-state manipulation on platforms without `MSG_NOSIGNAL`; error strings on Windows are hand-mapped and incomplete by nature.
- Study notes: callers still create sockets with native `socket()`, but must use this layer for lifecycle portability.

## `sources/babeltrace/src/compat/stdio.h`
- Purpose: fallback `getline()` implementation.
- Important symbols/configuration: `_bt_getline_bufalloc()` grows the caller buffer exponentially with a floor of `BT_GETLINE_MINBUFLEN`; `bt_getline()` reads with `fgetc()` until newline or EOF and always null-terminates on success.
- Dependencies/integration: standalone except for `BT_ASSERT_DBG`.
- Risks: character-by-character reading is slower than native `getline()`; error-flag semantics differ slightly from libc because stream internals are opaque.
- Study notes: returns `-1` with `errno = 0` for EOF before any bytes, matching usual getline-style end-of-input detection.

## `sources/babeltrace/src/compat/time.h`
- Purpose: portable wrappers for `gmtime_r()` and `localtime_r()`.
- Important symbols/configuration: MinGW path copies from thread-safe Windows `gmtime()`/`localtime()` storage into caller buffers; non-Windows path simply forwards to POSIX `_r` functions.
- Dependencies/integration: used where code wants `_r` APIs uniformly.
- Risks/study notes: Windows wrapper assumes the CRT’s per-thread static storage behavior described in the comment.

## `sources/babeltrace/src/compat/unistd.h`
- Purpose: portable wrapper for `sysconf()`.
- Important symbols/configuration: defines `_SC_PAGESIZE` and `bt_sysconf()` on MinGW using `GetNativeSystemInfo`; otherwise forwards to `sysconf()`.
- Dependencies/integration: used by `bt_common_get_page_size()` and thus by mmap/path-related code.
- Risks/study notes: Windows wrapper supports only `_SC_PAGESIZE`; all other names fail with `EINVAL`.

## `sources/babeltrace/src/compat/utc.h`
- Purpose: portable `timegm()` wrapper, with native, MinGW, and manual fallback implementations.
- Important symbols/configuration: `bt_timegm()` forwards to `timegm` or `_mkgmtime` when available; fallback computes seconds since Unix epoch manually and includes `bt_leapyear()`.
- Dependencies/integration: used wherever UTC `struct tm` to epoch conversion is needed without local-time interpretation.
- Risks: fallback explicitly does not normalize `struct tm` fields or populate weekday/year-day; overflow checking is minimal and only rejects obviously invalid field ranges.
- Study notes: manual implementation is deterministic and timezone-independent, but narrower than full libc `timegm()` behavior.

## `sources/babeltrace/src/cpp-common/bt2/borrowed-object-iterator.hpp`
- Purpose: generic iterator for wrapper containers that expose borrowed libbabeltrace2 objects by index.
- Important symbols/configuration: `BorrowedObjectIterator<ContainerT>`, deduced `Object` type, prefix/postfix increment, equality requiring `container.isSame()`, dereference via `operator*`, and arrow access returning `BorrowedObjectProxy<Object>`.
- Dependencies/integration: depends on `common/assert.h` and `borrowed-object-proxy.hpp`; intended for wrapper container classes in the C++ bt2 layer.
- Risks/study notes: iterator equality is only meaningful for iterators over the same container; container type must supply both `operator[]` and `isSame()`.

## `sources/babeltrace/src/cpp-common/bt2/borrowed-object-proxy.hpp`
- Purpose: tiny proxy enabling `operator->()` on temporary borrowed wrapper objects.
- Important symbols/configuration: `BorrowedObjectProxy<ObjT>` stores an `ObjT` by value, constructed from `ObjT::LibObjPtr`, and returns its address from both const and non-const `operator->`.
- Dependencies/integration: used by iterator and likely by other proxy-returning wrapper APIs.
- Risks/study notes: proxy lifetime is temporary-expression-bound, so callers must not persist the returned raw wrapper pointer.

## `sources/babeltrace/src/cpp-common/bt2/borrowed-object.hpp`
- Purpose: abstract base wrapper for non-owning libbabeltrace2 object pointers in the C++ API.
- Important symbols/configuration: template `BorrowedObject<LibObjT>`, const-converting copy/assignment guarded by `_assignableFromConst`, identity helpers `hash()`/`isSame()`, and raw access through `libObjPtr()`.
- Dependencies/integration: depends on `common/assert.h`; foundational for essentially all borrowed bt2 wrapper types.
- Risks: no nullable state and no refcount management; misuse after underlying object destruction is entirely on the caller/owning context.
- Study notes: the compile-time const-conversion rule mirrors C pointer qualification rules and prevents stripping constness through wrapper assignment.

## `sources/babeltrace/src/cpp-common/bt2/clock-class.hpp`
- Purpose: C++ wrapper for mutable and const `bt_clock_class` objects, with fluent setters, typed getters, identity/origin views, and exception-based error handling.
- Important symbols/configuration: `CommonClockClass<LibObjT>`, aliases `ClockClass`/`ConstClockClass`, `ClockOffset`, `ClockOriginView`, ref traits in `internal::ClockClassRefFuncs`, `Shared` ownership adapter, and methods covering frequency, offset, precision, accuracy, origin, namespace/name/uid, description, UUID, user attributes, graph MIP version, and cycles-to-ns conversion.
- Dependencies/integration: binds directly to the C API in `<babeltrace2/babeltrace.h>`, uses `SharedObject`, `value.hpp`, `identity-view.hpp`, `bt2c::CStringView`, `bt2c::UuidView`, and throws `MemoryError`/`OverflowError`.
- Risks: mutating methods are SFINAE-like only through `static_assert`, so misuse shows up at compile time; setters throw on memory error while many getters are `noexcept`, so API style is mixed but deliberate.
- Study notes: `origin()` is modeled as a separate view over the same clock class; `hasSameIdentity()` and free `isSameClockOrigin()` distinguish general identity from Unix-epoch equivalence semantics.

## `sources/babeltrace/src/cpp-common/bt2/clock-snapshot.hpp`
- Purpose: C++ borrowed wrapper for `bt_clock_snapshot`.
- Important symbols/configuration: `ConstClockSnapshot` exposes `clockClass()`, raw `value()`, implicit conversion to `std::uint64_t`, and `nsFromOrigin()` with overflow translated to `OverflowError`.
- Dependencies/integration: depends on the C clock snapshot API and reuses `BorrowedObject` plus `ConstClockClass`.
- Risks/study notes: snapshot wrapper is borrow-only and const-only here; conversion operator is convenient but can hide intent in arithmetic-heavy code.
