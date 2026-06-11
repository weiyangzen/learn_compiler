## `sources/lttng-tools/src/common/kernel-probe.cpp`
- Purpose: implements the runtime representation for `lttng_kernel_probe_location` variants, currently address-based and `symbol+offset`, including creation, destruction, copy, equality, hashing, payload serialization/deserialization, and MI/XML serialization.
- Important symbols: `lttng_kernel_probe_location_*_create`, getters like `*_address_get_address` / `*_symbol_get_name`, dispatchers `lttng_kernel_probe_location_serialize`, `*_create_from_payload`, `*_copy`, `*_hash`, and per-type function pointers stored in the base object (`equal`, `serialize`, `hash`, `mi_serialize`).
- Dependencies/integration: depends on internal comm structs from `lttng/kernel-probe-internal.hpp`, dynamic payload/buffer APIs, hashtable hash helpers, `mi_writer`, and `container_of`; this is the bridge between in-memory kernel probe rules and on-the-wire / MI representations used by sessiond/CLI paths.
- Risks/study notes: many invalid-type paths `abort()` instead of recovering; `serialize` appends raw comm structs, so ABI/layout in the internal headers matters; deserialization carefully validates NUL-terminated symbol strings and sizes, which is the key safety boundary to study.

## `sources/lttng-tools/src/common/location.cpp`
- Purpose: owns `lttng_trace_archive_location` objects for trace rotation/archive destinations, supporting local and relay-backed locations with refcounted lifetime management.
- Important symbols: factory helpers `lttng_trace_archive_location_local_create` / `_relay_create`, refcount API `get`/`put`, binary codec `lttng_trace_archive_location_create_from_buffer` and `lttng_trace_archive_location_serialize`, plus typed getters for local path and relay host/ports/protocol/path.
- Dependencies/integration: relies on `lttng/location-internal.hpp` comm structs and `urcu_ref`; consumed by MI output and likely rotation/session-management code to move archive destinations across process boundaries.
- Risks/study notes: deserialization trusts header lengths after only basic view validation and NUL checks; unknown `type` is a hard failure; object destruction is type-switched, so enum/schema drift would be ABI-sensitive.

## `sources/lttng-tools/src/common/locked-reference.hpp`
- Purpose: small RAII wrapper that returns a non-null reference together with an owning lock object so callers cannot accidentally use the referent outside the locking scope.
- Important symbols: template `lttng::locked_reference<WrappedType, UniqueLockType>`, storing `WrappedType& _value` and movable lock `_lock`, with pointer-like `operator*` and `operator->`.
- Dependencies/integration: generic C++ utility; intended for APIs that must transfer a held lock such as RCU read locks or mutex guards alongside lookup results.
- Risks/study notes: nullability is intentionally impossible, so failed lookups must be expressed by exception or alternate API; copying is compiler-defined by members, so usage should stay move-oriented.

## `sources/lttng-tools/src/common/lockfile.cpp`
- Purpose: provides singleton-style process locking through lock files, abstracting over `flock()` and POSIX record locks depending on build configuration.
- Important symbols: internal `lock_file()` with `#ifdef HAVE_FLOCK`, and exported `utils_create_lock_file(const char *filepath)` which opens the file and acquires a non-blocking exclusive lock.
- Dependencies/integration: uses `open`, `close`, `flock` or `fcntl(F_SETLK)`, logging/assert macros, and is the implementation behind the public lockfile helper in the header.
- Risks/study notes: semantics differ materially between `flock` and POSIX locks; the header explicitly documents the fork/exec caveat on non-`flock` systems; returned fd must remain open for lock lifetime.

## `sources/lttng-tools/src/common/lockfile.hpp`
- Purpose: declares `utils_create_lock_file` and documents cross-platform locking semantics.
- Important symbols: single public API `int utils_create_lock_file(const char *filepath);`.
- Dependencies/integration: paired directly with `lockfile.cpp`; the header-level comment is important because caller correctness depends on keeping the returned fd alive.
- Risks/study notes: no RAII wrapper is provided here, so misuse by closing or duplicating descriptors is a caller concern.

## `sources/lttng-tools/src/common/log-level-rule.cpp`
- Purpose: models log-level filter rules for tracing event rules, with two variants: exact match and “at least as severe as”.
- Important symbols: constructors/getters `lttng_log_level_rule_exactly_*` and `*_at_least_as_severe_as_*`, codec `lttng_log_level_rule_create_from_payload` / `_serialize`, utility operations `is_equal`, `copy`, `hash`, `to_loglevel`, and MI serializer `lttng_log_level_rule_mi_serialize`.
- Dependencies/integration: uses internal comm layout from `lttng/log-level-rule-internal.hpp`, dynamic payload buffers, hashtable hashing, and MI element names from `mi-lttng.hpp`; integrates into event-rule serialization and MI reporting.
- Risks/study notes: unknown deserialized rule types `abort()` instead of yielding invalid status; serialized form is a tiny fixed struct, so ABI drift in `type` or `level` fields is important; null rule serializes as no-op (`ret = 0`), which callers must interpret correctly.

## `sources/lttng-tools/src/common/logging-utils.cpp`
- Purpose: logs basic host system information using `uname(2)` at a caller-specified error/logging level.
- Important symbols: `lttng::logging::log_system_information(lttng_error_level error_level)`.
- Dependencies/integration: depends on `common/logging-utils.hpp`, `uname`, and logging macros like `PERROR` and `LOG`; useful as a diagnostic helper in daemon or CLI startup/error paths.
- Risks/study notes: implementation is intentionally minimal; the visible code has a macro-style footgun (`PERROR(...)` immediately followed by `return;`) that depends on macro expansion formatting being well-behaved.

## `sources/lttng-tools/src/common/logging-utils.hpp`
- Purpose: declares the system-information logging helper in namespace `lttng::logging`.
- Important symbols: `void log_system_information(lttng_error_level error_level);`.
- Dependencies/integration: includes `common/error.hpp` for the logging level type and pairs directly with the `.cpp`.
- Risks/study notes: header is trivial; the interesting behavior lives entirely in the implementation and the logging macros.

## `sources/lttng-tools/src/common/lttng-elf.cpp`
- Purpose: implements low-level ELF parsing utilities used to resolve function symbols and SDT probe locations to file offsets without libelf, handling 32/64-bit and mixed endianness files.
- Important symbols: lifecycle `lttng_elf_create` / `_destroy`, validation/parsing helpers `lttng_elf_validate_and_populate`, `populate_elf_header`, `populate_section_header`, section accessors `lttng_elf_get_section_hdr_by_name`, `lttng_elf_get_section_name`, `lttng_elf_get_section_data`, address conversion `lttng_elf_convert_addr_in_text_to_offset`, and public APIs `lttng_elf_get_symbol_offset` / `lttng_elf_get_sdt_probe_offsets`.
- Dependencies/integration: depends on raw ELF structs from `<elf.h>`, endianness helpers, `lttng_read`, file-descriptor APIs, and LTTng error codes; this is a key binary-tooling component for userspace probe resolution and SDT tracepoint lookup.
- Risks/study notes: parsing is hand-rolled and pointer-heavy; several places assume section bounds and note contents are sane after limited checks; `.text` conversion rejects addresses outside the section and uses file offsets, so PIE/relocation assumptions matter; `MAX_SECTION_DATA_SIZE` caps allocation, which is an important hardening measure.

## `sources/lttng-tools/src/common/lttng-elf.hpp`
- Purpose: exposes the ELF-resolution APIs as exported C linkage.
- Important symbols: `lttng_elf_get_symbol_offset(int fd, char *symbol, uint64_t *offset)` and `lttng_elf_get_sdt_probe_offsets(int fd, const char *provider_name, const char *probe_name, uint64_t **offsets, uint32_t *nb_probe)`.
- Dependencies/integration: wraps the `.cpp` implementation for use from C or C++ callers across shared-library boundaries via `LTTNG_EXPORT`.
- Risks/study notes: API is fd-based, so caller-owned descriptor lifetime and positioning must be considered; returned `offsets` allocation ownership is implied by the implementation but not documented here.

## `sources/lttng-tools/src/common/lttng-kernel-old.hpp`
- Purpose: preserves legacy kernel DebugFS ABI structs used to speak to older `lttng-modules` layouts.
- Important symbols: legacy packed layout equivalents such as `lttng_kernel_abi_old_context`, `_old_kprobe`, `_old_kretprobe`, `_old_event`, `_old_channel`, and related padding macros.
- Dependencies/integration: includes the current kernel ABI header for shared enums/constants, but keeps separate struct layouts without `LTTNG_PACKED`; this is ABI-compatibility glue, not business logic.
- Risks/study notes: padding constants and field order are the whole point; any accidental change breaks compatibility with older kernels/modules, so this file should be treated as wire-format/ABI data, not normal C++ structs.

## `sources/lttng-tools/src/common/lttng-kernel.hpp`
- Purpose: defines the current userspace/kernel ABI surface copied from `lttng-modules`, including enums and packed structs for channels, events, probes, counters, syscall filters, notifier payloads, and session metadata.
- Important symbols: enums like `lttng_kernel_abi_instrumentation`, `*_context_type`, `*_syscall_*`, `*_tracker_type`; packed structs such as `lttng_kernel_abi_event`, `_channel`, `_syscall`, `_counter_conf`, `_event_notifier`, `_session_name`, `_session_creation_time`, and many others.
- Dependencies/integration: includes public LTTng constants/events plus `LTTNG_PACKED` from `macros.hpp`; this header is central ABI contract material shared with kernel control paths and ioctl-style marshaling.
- Risks/study notes: every field size, enum value, padding array, and `LTTNG_PACKED` marker is ABI-critical; this is the highest-sensitivity file in the set for binary compatibility and backward/forward interoperability.

## `sources/lttng-tools/src/common/macros.hpp`
- Purpose: defines core project-wide utility macros/templates for assertions, safe-ish raw allocation, POD/triviality enforcement around `malloc/free/memcpy/memset`, diagnostics suppression, linkage helpers, and `container_of`.
- Important symbols: `LTTNG_ASSERT`, `zmalloc`, typed `calloc`/`malloc`, deleted `free`/`memcpy`/`memmove` overload guards, `LTTNG_PACKED`, `ATTR_FORMAT_PRINTF`, `lttng_strncpy`, and `lttng::utils::container_of`.
- Dependencies/integration: foundational header used everywhere in this subset; it mixes C macro conventions with C++ template metaprogramming to constrain unsafe libc patterns.
- Risks/study notes: the typed `malloc` wrappers shadow libc names and can be confusing; safety checks rely on type traits and are intentionally relaxed for older GCC; `container_of` depends on member-pointer offset computation and is used heavily in polymorphic C-style structs.

## `sources/lttng-tools/src/common/make-unique-wrapper.hpp`
- Purpose: provides a helper to wrap C-API resources in `std::unique_ptr` with a compile-time deleter function.
- Important symbols: `lttng::memory::free(Type *ptr)` adapter and `lttng::make_unique_wrapper<WrappedType, DeleterFunc>(WrappedType *instance)`.
- Dependencies/integration: builds on `meta-helpers.hpp` deleter-class generation and is intended for local RAII adoption around existing `create/destroy` or `malloc/free` APIs.
- Risks/study notes: this is a convenience wrapper, not a domain wrapper; ownership semantics stay exactly as defined by the passed deleter, so mismatch between allocator and deleter is the main hazard.

## `sources/lttng-tools/src/common/make-unique.hpp`
- Purpose: backfills a simple `make_unique` utility in namespace `lttng`.
- Important symbols: `template <typename Type, typename... Args> std::unique_ptr<Type> make_unique(Args&&...args)`.
- Dependencies/integration: thin wrapper over `new` and `std::unique_ptr`; likely exists for portability or consistency with older standard-library baselines.
- Risks/study notes: unlike `std::make_unique`, this local helper is always available in project namespace, so name collisions and redundant use in newer code are the only notable concerns.

## `sources/lttng-tools/src/common/math.hpp`
- Purpose: tiny numeric helper namespace, currently only testing whether an integral value is a power of two.
- Important symbols: `lttng::math::is_power_of_two(IntegralType value)`.
- Dependencies/integration: uses `std::is_integral` and `__builtin_popcount`; useful for validating ring-buffer/channel settings such as subbuffer counts.
- Risks/study notes: `__builtin_popcount` operates on `unsigned int`, so this implementation is only obviously correct for types fitting that width; larger integral types would need `popcountll`-style handling.

## `sources/lttng-tools/src/common/meta-helpers.hpp`
- Purpose: defines a metaprogramming helper that manufactures a `std::unique_ptr` deleter type from a plain C-style destroy function.
- Important symbols: `lttng::memory::create_deleter_class<WrappedType, DeleterFunction>` with nested `deleter` and call operator returning `std::unique_ptr<WrappedType, deleter>`.
- Dependencies/integration: supporting utility for `make-unique-wrapper.hpp`; decouples deleter type construction from repeated handwritten lambdas or structs.
- Risks/study notes: simple and compile-time only; correctness depends entirely on the deleter function signature matching `WrappedType *`.

## `sources/lttng-tools/src/common/mi-lttng-4.2.xsd`
- Purpose: XML schema for the LTTng machine interface version `4.2`, defining allowed output structure, enums, ranges, and polymorphic subtypes for commands and entities.
- Important symbols/configuration: schema version `4.2`, namespace `https://lttng.org/xml/ns/lttng-mi`, typed definitions for events, channels, sessions, locations, kernel probe locations, userspace probe locations, log level rules, triggers/actions/conditions, rotation schedules, and data stream memory usage reporting.
- Dependencies/integration: the schema mirrors MI element names emitted by `mi-lttng.cpp` and serializers like `kernel-probe.cpp` / `log-level-rule.cpp`; it is effectively the external contract for XML consumers.
- Risks/study notes: schema/code drift is the main risk; several types encode ABI-like constraints such as `name_type` max length 255 and kernel/userspace probe subtype choices, so changes must stay synchronized with MI constant strings and serializer behavior.

## `sources/lttng-tools/src/common/mi-lttng.cpp`
- Purpose: central implementation of LTTng machine-interface XML emission, defining schema/version constants, string mappings for many enums, and writer helpers for sessions, domains, channels, events, contexts, trackers, snapshots, rotation, probe locations, and memory-usage reporting.
- Important symbols: global MI string constants, writer lifecycle `mi_lttng_writer_create/destroy`, element helpers `*_open`, `*_close`, primitive element writers, enum-to-string mappers like `mi_lttng_loglevel_string`, `mi_lttng_domaintype_string`, and higher-level serializers such as `mi_lttng_channel_attr`, `mi_lttng_event`, `mi_lttng_rotate`, `mi_lttng_data_stream_info_sets`.
- Dependencies/integration: depends on config-writer/config-session string constants, public LTTng object getters, snapshot/session/channel/event APIs, tracker APIs, and trace archive location getters; this is the main XML-output integration layer used by CLI/reporting commands.
- Risks/study notes: very wide surface area means schema drift and missing enum cases are realistic maintenance risks; many default cases `abort()` because unknown enum values are treated as impossible; the local `xml_element_guard` is a useful pattern to study because it reduces unbalanced XML close errors in newer code paths.
