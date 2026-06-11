## `sources/lttng-modules/include/instrumentation/syscalls/x86-64-syscalls_pointers.h`
- Auto-generated x86-64 syscall tracepoint specification for pointer-bearing syscalls, generated from `x86-64-syscalls 6.0.7`; the file explicitly says not to edit it manually.
- In the normal branch (`!CREATE_SYSCALL_TABLE`), it declares hundreds of `SC_LTTNG_TRACEPOINT_EVENT(...)` definitions. Each event classifies arguments with `sc_in`, `sc_out`, or `sc_inout`, and uses `ctf_user_string(...)` for pathname-like user strings while most other pointer arguments are emitted as typed addresses.
- It depends on `<lttng/tracepoint-event.h>`, `<linux/syscalls.h>`, plus local override headers. The override mechanism is central: `OVERRIDE_64_*` macros let hand-written variants replace auto-generated events for syscalls needing richer decoding.
- In the `CREATE_SYSCALL_TABLE` branch, it emits `TRACE_SYSCALL_TABLE(name, name, nr, argc)` entries that bind syscall names to syscall numbers and argument counts. This is the ABI-facing dispatch table that must stay aligned with the kernel syscall numbering.
- Integration detail: `#include <lttng/define_trace.h>` is intentionally outside the include guard so the tracepoint machinery can reread the header and instantiate generated probes.
- Risks/study notes: because the file is generated from a specific syscall list version, kernel drift is the main maintenance risk. Also, most pointer fields only record pointer values, not pointed-to contents, so higher-fidelity decoding is only available where overrides exist.

## `sources/lttng-modules/include/instrumentation/syscalls/x86-64-syscalls_pointers_override.h`
- Hand-written overrides for syscalls whose default pointer-only encoding is insufficient, especially socket address syscalls and `pipe`.
- `OVERRIDE_64_connect` uses `SC_LTTNG_TRACEPOINT_EVENT_CODE` with `TP_locvar` scratch fields and `TP_code_pre` no-fault user memory reads to decode `sa_family`, IPv4/IPv6 address bytes, and network-order port. It emits both the raw pointer and decoded endpoint fields.
- `LTTNG_SYSCALL_ACCEPT_locvar` and `LTTNG_SYSCALL_ACCEPT_code_pre` factor shared logic for `accept` and `accept4`, including reading `upeer_addrlen` from userspace and decoding returned sockaddr contents when large enough.
- `OVERRIDE_64_pipe` changes the default `int *` output to `ctf_user_array(int, fildes, fildes, 2)`, so the trace contains both pipe fds rather than just the pointer value.
- In the `CREATE_SYSCALL_TABLE` branch it overrides a small set of table entries (`clone`, `execve`, `getcpu`), using the same `TRACE_SYSCALL_TABLE` format as the generated file.
- Risks/study notes: the code is careful about fault-tolerant userspace reads, but it is still tightly coupled to kernel socket structure layouts (`sockaddr_in`, `sockaddr_in6`, `in6_u.u6_addr8`). This header is the best place to study how LTTng enriches syscall trace payloads beyond the generator’s default behavior.

## `sources/lttng-modules/include/lttng/abi-old.h`
- Defines the pre-2.14 style kernel/userspace ABI structures and ioctl numbers kept for backward compatibility; the file comment calls out that it lacks compat 32/64-bit support.
- Old structs such as `lttng_kernel_abi_old_channel`, `..._old_event`, `..._old_context`, and the old counter structs use fixed padding blocks to preserve layout expectations across versions.
- It includes `<linux/fs.h>` and `<lttng/abi.h>`, so the old ABI is explicitly layered beside the current ABI rather than fully separate.
- Ioctl numbers occupy the older reserved ranges (`0x40`..`0x44`, `0x50`..`0x53`, `0x60`..`0x61`, `0x70`, `0x80`..`0x84`, `0xC0`..`0xC2`), matching the reservation comments in `abi.h`.
- Counter support here uses fixed-size packed arrays (`LTTNG_KERNEL_ABI_OLD_COUNTER_DIMENSION_MAX == 4`) instead of the newer pointer-and-length style descriptors.
- Risks/study notes: layout compatibility is the whole point, so padding and `__attribute__((packed))` matter as much as field meaning. When comparing old vs current ABI, watch field reordering, added length fields, and ioctl number reservations.

## `sources/lttng-modules/include/lttng/abi.h`
- Main kernel/userspace ABI header. It defines the current ABI version (`major 2`, `minor 7`), ioctl numbers, packed control structures, and enum values shared with userspace tools.
- Core configuration structures are `lttng_kernel_abi_channel`, `..._event`, `..._event_notifier`, `..._context`, `..._filter_bytecode`, tracker args, and the counter-family structs. Many newer structs carry explicit `len` fields or pointer-sized `uint64_t` members for extensibility.
- Important enums model instrumentation kinds, syscall entry/exit and ABI selection, event match policy, session output format, context types, tracker types, and counter schema. `lttng_kernel_abi_event` also carries a user token and an `event_ext` pointer for opt-in extensions.
- Counter support is noticeably more modern than in `abi-old.h`: dimensions, keys, actions, descriptor queries, and optional experimental read/aggregate/clear operations are all represented explicitly.
- Ioctl numbering is carefully partitioned and annotated with reservations for old ABI ranges. The header also keeps “wrong direction but compatible” legacy aliases such as `LTTNG_KERNEL_ABI_OLD_SESSION_SET_NAME`.
- Risks/study notes: this file is ABI-critical. Packed layout, explicit integer widths, and ioctl number stability are non-negotiable. Study it together with `abi-old.h` to understand what changed and why backward-compatible shims still exist.

## `sources/lttng-modules/include/lttng/align.h`
- Small kernel-only alignment helper header used for pointer and offset alignment calculations.
- Defines `ALIGN_FLOOR`, `PTR_ALIGN_FLOOR`, `object_align`, `object_align_floor`, `offset_align`, and `offset_align_floor`. The last two compute the adjustment needed to move to the next or previous power-of-two alignment boundary.
- Depends on `<linux/types.h>` and `<lttng/bug.h>`. `BUILD_RUNTIME_BUG_ON(...)` enforces that alignment arguments are non-zero powers of two.
- Integration role is low-level utility: these macros are intended for buffer layout and object placement code where both upward and downward alignment are needed.
- Risks/study notes: macro arguments are arithmetic expressions, so read them as compile-time code rather than functions. `offset_align_floor` is easy to misread; it returns the amount to subtract, not the aligned address itself.

## `sources/lttng-modules/include/lttng/bitfield.h`
- Endianness-aware bitfield read/write helper library, originally MIT-licensed and branded `_BABELTRACE_BITFIELD_H`, reused by LTTng.
- It builds a macro framework for safe bit masking and shifting: `_bt_cast_value_to_unsigned*`, `_bt_make_mask*`, `_bt_safe_lshift`, `_bt_safe_rshift`, then layered `_bt_bitfield_write_*` and `_bt_bitfield_read_*` implementations for little- and big-endian layouts.
- The file assumes two’s-complement signed integers and either arithmetic right shift or a compensating emulation path. It only supports value sizes up to 64 bits through the cast helpers.
- Public entry points are `bt_bitfield_write`, `bt_bitfield_write_le`, `bt_bitfield_write_be`, and matching read macros, selected by `__BYTE_ORDER` from `<lttng/endian.h>`.
- Integration role is binary-format serialization/deserialization, especially where fields are packed at bit granularity rather than byte boundaries.
- Risks/study notes: this is macro-heavy, branchy code with a lot of implicit invariants. The most important study points are sign-handling, partial-shift splitting, and how native-endian aliases intentionally map to byte-granular fallbacks on the opposite-endian helpers.

## `sources/lttng-modules/include/lttng/bug.h`
- Defines a single convenience macro, `BUILD_RUNTIME_BUG_ON(condition)`, to turn invariant checks into either compile-time or runtime failures.
- If `condition` is compile-time constant, it emits `BUILD_BUG_ON(condition)`; otherwise it emits `BUG_ON(condition)`. Constant false conditions compile away.
- Integration role is defensive programming in utility headers like `align.h`, where callers may pass constants or runtime values and the code wants the strongest possible check in both cases.
- Risks/study notes: this header assumes `BUILD_BUG_ON` and `BUG_ON` are already available from surrounding kernel includes; it does not include the defining kernel headers itself.

## `sources/lttng-modules/include/lttng/bytecode.h`
- Describes the on-wire/in-memory format of LTTng filter bytecode instructions and operands.
- Small packed operand structs (`field_ref`, `get_symbol`, `get_index_u16`, `literal_numeric`, etc.) are paired with a large `enum bytecode_op` covering arithmetic, comparisons, string and glob matching, type casts, context/payload traversal, field loads, and returns.
- Comments state that offsets are absolute from the start of the bytecode. Instruction wrappers like `load_op`, `binary_op`, `logical_op`, and `return_op` define the minimal encoded instruction headers.
- Integration role is shared contract between bytecode producers, linkers, and the runtime interpreter referenced elsewhere in the subsystem.
- Risks/study notes: opcode numeric values and packed operand layouts are compatibility-sensitive. The enum also shows the evolution from simple field-ref loads to structured traversal (`GET_*_ROOT`, `GET_SYMBOL_FIELD`, `GET_INDEX_*`, `LOAD_FIELD_*`), which is a useful study path.

## `sources/lttng-modules/include/lttng/clock.h`
- Declares the plugin interface for registering a trace clock implementation with LTTng.
- `struct lttng_trace_clock` requires callbacks for `read64`, `freq`, `uuid`, `name`, and `description`. `LTTNG_MODULES_UUID_STR_LEN` is fixed at 37, implying space for a UUID string plus terminator.
- Two registration functions, `lttng_clock_register_plugin(...)` and `lttng_clock_unregister_plugin(...)`, take both the clock vtable and the owning `struct module *`.
- Integration role is abstraction of timestamp source and metadata identification away from the core tracer.
- Risks/study notes: plugin lifetime and module ownership are the key concerns. The header only defines the contract, so the callback semantics and error handling have to be studied in the implementation.

## `sources/lttng-modules/include/lttng/cpuhotplug.h`
- Declares LTTng CPU hotplug integration points, but only for kernels `>= 4.10.0`.
- `enum lttng_cpuhp_component` tags registered callbacks by subsystem area: ring buffer frontend/backend/iterator and perf-counter contexts. `struct lttng_cpuhp_node` embeds a component tag plus an `hlist_node`.
- Exposes hotplug state variables (`lttng_hp_prepare`, `lttng_hp_online`, plus ring-buffer copies) and callback prototypes for backend prepare, frontend online/offline/dead, iterator online, and ring-buffer state setters.
- Integration role is coordinating per-cpu data structures with kernel CPU online/offline transitions, especially ring buffers and perf events.
- Risks/study notes: all declarations disappear on older kernels, so callers must be version-aware. This header is mostly glue code and state-sharing rather than standalone logic.

## `sources/lttng-modules/include/lttng/define_trace.h`
- Meta-header that drives tracepoint instantiation when a probe source defines `CREATE_TRACE_POINTS`.
- It temporarily undefines the tracepoint declaration macros so the included trace header is reread for generation rather than declaration, resolves `TRACE_INCLUDE_FILE` and `TRACE_INCLUDE_PATH`, defines `TRACE_HEADER_MULTI_READ`, and re-includes the trace header via `TRACE_INCLUDE(...)`.
- After inclusion it optionally pulls in `<lttng/tracepoint-event-impl.h>` under `LTTNG_PACKAGE_BUILD`, then cleans up macro state and re-enables `CREATE_TRACE_POINTS` for later files.
- Integration role is standard tracepoint code generation plumbing adapted for LTTng’s macro set (`LTTNG_TRACEPOINT_EVENT*` rather than plain kernel tracepoints).
- Risks/study notes: include ordering and macro state are everything here. Bugs in `TRACE_INCLUDE_*` definitions or stray macro leakage can silently break probe generation.

## `sources/lttng-modules/include/lttng/endian.h`
- Thin compatibility shim that normalizes byte-order macros for both kernel and non-kernel builds.
- In kernel mode it includes `<asm/byteorder.h>`, maps `__BIG_ENDIAN`/`__LITTLE_ENDIAN` to `__BYTE_ORDER`, and defines missing numeric constants if necessary. Outside the kernel it falls back to `<endian.h>`.
- Integration role is to give higher-level headers like `bitfield.h` and trace field macros a stable `__BYTE_ORDER` vocabulary regardless of environment.
- Risks/study notes: very small header, but it is foundational. If endianness macros are inconsistent here, every byte-order-sensitive encoder/decoder above it becomes suspect.

## `sources/lttng-modules/include/lttng/event-notifier-notification.h`
- Public declaration for sending an event notifier notification from kernel instrumentation code.
- The single function, `lttng_event_notifier_notification_send(...)`, takes the event notifier object, interpreter stack data, probe context, and notification context, so it sits at the boundary between event matching/capture and transport delivery.
- Depends on `<lttng/events.h>` for the opaque types used in the signature.
- Risks/study notes: this header is pure API surface; behavior, buffering, and failure modes are not visible here and must be studied in the implementation.

## `sources/lttng-modules/include/lttng/events-internal.h`
- Central private header for the LTTng kernel tracer. It defines the internal object model for events, enablers, sessions, channels, counters, metadata, bytecode runtimes, notifiers, transports, trackers, and context fields, plus a large set of subsystem APIs.
- Key private wrappers mirror public objects through `priv`/`pub` pairing: `lttng_kernel_event_common_private`, `..._session_common_private`, `..._recorder_private`, `..._notifier_private`, `..._channel_*_private`, and `lttng_kernel_session_private`. This is the main encapsulation pattern visible in the header.
- Syscall tracing internals are represented by `lttng_kernel_syscall_table`, with separate dispatch tables for native/compat and entry/exit paths, plus wildcard/unknown syscall buckets and an active filter. Bytecode internals are represented by `lttng_kernel_bytecode_node` and `..._runtime`, with interpreter hooks and runtime-linked context.
- Context handling is another major subsystem: `lttng_kernel_ctx_field`, `lttng_kernel_ctx`, perf-counter context state, many `lttng_add_*_to_ctx(...)` helpers, and inline type downcasts such as `lttng_kernel_get_type_integer(...)`.
- The header is full of configuration gates. Unsupported features often degrade to inline stubs returning `-ENOSYS`, `-ENOENT`, or no-op behavior for syscalls, kprobes, uprobes, kretprobes, perf counters, and namespace contexts.
- Risks/study notes: this file is the architectural map of the module and also a coupling hotspot. The most useful study path is: enabler -> event creation/matching -> bytecode linking -> channel/session ownership -> metadata/transport emission. Also note the heavy use of Linux list/hlist/container patterns and version/config conditionals.

## `sources/lttng-modules/include/lttng/events-nowrite.h`
- Defines the “no-write” flavor of the CTF field macros by mapping public `ctf_*_nowrite` and `ctf_user_*_nowrite` forms to the lower-level `_ctf_*` backends with `_nowrite = 1`.
- It covers integers, arrays, sequences, strings, enums, network-endian variants, text/bitfield encodings, and user-memory variants.
- Integration role is to keep metadata/type handling consistent while suppressing actual payload writes, which is useful for sizing or schema-only passes in the tracepoint codegen pipeline.
- Risks/study notes: this file is pure macro policy. It only makes sense in the larger include choreography with `events-reset.h` and the underlying `_ctf_*` definitions.

## `sources/lttng-modules/include/lttng/events-reset.h`
- Resets the LTTng tracepoint DSL by undefining and redefining declaration, field, and encoding macros to empty expansions.
- It wipes both structural tracepoint macros (`LTTNG_TRACEPOINT_EVENT_*`, `TP_PROTO`, `TP_FIELDS`, etc.) and the large family of `ctf_*`, `ctf_user_*`, and `_ctf_*` helpers.
- Integration role is hygiene between different macro-expansion passes over trace headers: declaration pass, sizing pass, write pass, no-write pass, and code generation all need clean macro state.
- Risks/study notes: include order is critical. If this reset layer is skipped or partially applied, stale macro definitions can corrupt later tracepoint expansions in hard-to-debug ways.

## `sources/lttng-modules/include/lttng/events-write.h`
- Defines the normal “write payload” flavor of the CTF field macros by mapping `ctf_*` and `ctf_user_*` to `_ctf_*` backends with `_nowrite = 0`.
- It provides the standard scalar, array, sequence, string, enum, text, network-endian, and bitfield forms, plus a large set of `*_type` convenience wrappers for type-only schema declarations.
- Compared with `events-nowrite.h`, this is the data-emitting path used by ordinary tracepoint field definitions.
- Integration role is core trace payload generation: the syscall tracepoint headers and other instrumentation headers expand through these macros to describe what gets recorded.
- Risks/study notes: this is macro plumbing rather than executable logic, but it is ABI-relevant because it determines field encoding choices. Compare it directly with `events-nowrite.h` to understand how LTTng separates schema description from actual buffer writes.
