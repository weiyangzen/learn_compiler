## `sources/lttng-modules/src/lttng-events.c`
Purpose: core session/event registry and lifecycle manager for LTTng kernel tracing. It owns global lists for sessions, event notifier groups, buffer transports, and counter transports, and coordinates creation, enable/disable, metadata emission, teardown, and module init/exit.

Important symbols/configuration: `sessions_mutex` serializes almost all registry state; `lttng_session_create/destroy/enable/disable()`, `lttng_channel_buffer_create()`, `lttng_kernel_event_create()` are the main object factories; `lttng_sync_event_list()` applies enablers to concrete events; `lttng_metadata_output_channel()` streams cached metadata into the metadata ring buffer; `LTTNG_KERNEL_ABI_SESSION_OUTPUT_FORMAT_CTF_1_8` vs `CTF_2` controls metadata writers; per-type slab caches back recorder/counter/notifier event objects.

Dependencies: pulls in metadata generators (`metadata-ctf-1-8.h`, `metadata-ctf-2.h`, `lttng-metadata-print.h`), syscall registration, probe backends (`kprobes`, `kretprobes`, `uprobes`), transport abstractions, counter backends, ring buffer front/backends, and many kernel wrappers for version portability.

Integration role: this is the hub that connects user-facing ABI objects to transport implementations and probe descriptors. Enablers are policy objects; concrete events are created lazily from probe descriptors or syscall tables and then registered/unregistered with the relevant instrumentation backend.

Risks: heavy reliance on `sessions_mutex` makes lock ordering and long critical sections important; partial failures during event creation/metadata statedump must leave no leaked module refs or half-linked events; enable/disable behavior differs by instrumentation (`uprobes` explicit, lazy sync for tracepoints/syscalls/kprobes/kretprobes); ID exhaustion and counter-key coalescing paths are easy bug surfaces.

Study notes: follow the object graph first: session -> channel -> event/enabler -> transport/probe. The lazy sync path (`lttng_event_enabler_ref_events()` -> `lttng_sync_event_list()`) is the key control flow for understanding how requested events become active registrations.

## `sources/lttng-modules/src/lttng-kernel-mj-gen.c`
Purpose: small stateful JSON emitter for internal metadata generation.

Important symbols/configuration: `lttng_kernel_mj_gen_init()` initializes the session-local stack; state machine uses `STATE_*` bitmasks to track init/array/object and empty/non-empty cases; public emitters are `lttng_kernel_mj_gen_null/bool/uint/sint/str/raw/open_array/close_array/open_obj/close_obj()`.

Dependencies: writes through `lttng_metadata_print*()` into the session metadata cache; stores state in `session->priv->mj_gen`; relies on `LTTNG_KERNEL_MJ_GEN_STACK_DEPTH` from internal headers.

Integration role: provides structured JSON emission for newer metadata formats without each caller manually managing commas, quoting, and nesting.

Risks: stack overflow/underflow return `-ENOSPC`/`-EINVAL`; key emission is only valid in object state; numeric formatting uses fixed 32-byte buffers, which is fine for 64-bit integers but worth preserving if types expand.

Study notes: `gen_quoted_str()` is the important correctness routine because it escapes control characters, `"` and `\` as `\u00xx`. The comma/key/state helpers are intentionally minimal and assume callers maintain valid open/close pairing.

## `sources/lttng-modules/src/lttng-kprobes.c`
Purpose: implements kprobe-backed LTTng events.

Important symbols/configuration: `lttng_kprobes_event_handler_pre()` is the runtime probe callback; `lttng_kprobes_init_event()` synthesizes a temporary `lttng_kernel_event_desc` and binds `tp_class`; `_lttng_kprobes_register()` populates and registers a kernel `struct kprobe`.

Dependencies: kernel kprobes API, tracker lookups from sessions, ring buffer event write path, notifier send path, counter hit path, and `wrapper_vmalloc_sync_mappings()` before registration.

Integration role: used by `lttng-events.c` when an event enabler requests `LTTNG_KERNEL_ABI_KPROBE`. The handler dispatches uniformly based on event kind: recorder writes payload, notifier sends notification, counter increments.

Risks: handler runs in probe context, so only non-blocking/minimal work is safe; path filtering via PID/UID/GID trackers is duplicated per hit and must stay cheap; event descriptions are dynamically allocated and must be freed with matching private cleanup.

Study notes: payload is only the probed instruction pointer (`ip` field), so semantic richness comes from probe placement rather than argument decoding.

## `sources/lttng-modules/src/lttng-kretprobes.c`
Purpose: implements return-probe integration, including paired entry/exit events sharing one `kretprobe`.

Important symbols/configuration: `struct lttng_krp` owns the kernel `kretprobe`, symbol/addr targeting, two event pointers (`entry`/`exit`), registration refcount, and allocation kref; `_lttng_kretprobes_handler()` is the common runtime handler; `lttng_kretprobes_create_krp()` and `lttng_kretprobes_init_event()` build shared state.

Dependencies: kretprobe wrapper APIs, ring buffer/counter/notifier dispatch, session trackers, and module refcounting.

Integration role: `lttng-events.c` creates two logical events (`*_entry`, `*_exit`) from one enabler and one shared `lttng_krp`; registration is reference-counted so the underlying kernel probe exists once while either side is active.

Risks: shared lifetime is subtle: event private cleanup decrements `kref_alloc`, while register/unregister uses separate `refcount_register`; bugs here would double-unregister or leak probes. Entry/exit payload contains `ip` and `parent_ip`, so ABI consumers depend on field order/types.

Study notes: unlike plain kprobes, event descriptors are distinct per logical event name, but the actual probe machinery is shared.

## `sources/lttng-modules/src/lttng-metadata-print.c`
Purpose: append-only writer utilities for the per-session metadata cache.

Important symbols/configuration: `lttng_metadata_begin/end()` implement producer nesting using `metadata_cache->producing`; `lttng_metadata_print_len()` grows the `vzalloc`d cache on demand; `lttng_metadata_vprintf/printf()` are formatting helpers.

Dependencies: session metadata cache structure, mutex/atomic synchronization, `vzalloc/vfree`, and wait queues on `metadata_stream`.

Integration role: common write primitive used by CTF metadata generators and the JSON metadata generator. It also wakes blocked metadata readers when the outermost producer finishes.

Risks: callers must already be inside a metadata production region and usually under `sessions_mutex`; reallocation invalidates previous data pointers, so readers rely on the cache mutex for safety.

Study notes: production is transaction-like: nested producers share the same lock, and wakeups only happen when the outermost call completes.

## `sources/lttng-modules/src/lttng-metadata-print.h`
Purpose: public declarations for metadata cache write helpers.

Important symbols/configuration: exposes `lttng_metadata_begin/end`, raw append helpers, and formatted printing entry points.

Dependencies: `va_list` wrapper plus LTTng session/internal event types.

Integration role: used by metadata formatting code (`lttng-kernel-mj-gen.c`, CTF metadata emitters, and session/event statedump paths).

Risks: none in the header itself; correctness depends on callers respecting begin/end discipline.

Study notes: this header is the narrow API boundary around metadata cache mutation.

## `sources/lttng-modules/src/lttng-probes.c`
Purpose: global registry for tracepoint-style probe providers and their event descriptors.

Important symbols/configuration: `_probe_list` stores active providers; `lazy_probe_init` defers provider registration; `lttng_kernel_probe_register/unregister()` are exported; `lttng_event_desc_get/put()` manage module refs for event descriptors; seq-file ops expose a tracepoint list view.

Dependencies: `sessions_mutex` from `lttng-events.c`, pending-event fixup hooks, provider descriptor structures, and generated enum sorting initialization.

Integration role: when sessions/enablers request tracepoint events by name or glob, this registry is searched for matching descriptors. Lazy registration allows modules to register while active sessions trigger immediate fixup.

Risks: lookup is linear over providers and events; provider naming convention is enforced at runtime, and violations only warn/skip robustness expectations; correctness of lazy fixup depends on `lazy_nesting` preventing re-entrancy.

Study notes: `lttng_get_probe_list_head()` is not a trivial getter; it can mutate state by flushing lazy providers first.

## `sources/lttng-modules/src/lttng-ring-buffer-client-discard.c`
Purpose: template instantiation for the standard relay ring buffer transport in discard mode with splice output.

Important symbols/configuration: sets `RING_BUFFER_MODE_TEMPLATE=RING_BUFFER_DISCARD`, string name `"discard"`, and output mode `RING_BUFFER_SPLICE`, then includes `lttng-ring-buffer-client.h`.

Dependencies: entirely driven by the shared template header.

Integration role: registers one concrete transport name, typically `"relay-discard"`.

Risks: behavior is defined in the template; this file only selects build-time mode/output.

Study notes: useful mainly as a transport variant marker, not for unique logic.

## `sources/lttng-modules/src/lttng-ring-buffer-client-mmap-discard.c`
Purpose: template instantiation for discard-mode relay transport with mmap output.

Important symbols/configuration: string name `"discard-mmap"` and `RING_BUFFER_OUTPUT_TEMPLATE=RING_BUFFER_MMAP`.

Dependencies: shared ring buffer client template.

Integration role: provides the mmap-capable discard transport variant.

Risks: same template caveats as above.

Study notes: compare only macro values against the other three transport wrappers.

## `sources/lttng-modules/src/lttng-ring-buffer-client-mmap-overwrite.c`
Purpose: template instantiation for overwrite-mode relay transport with mmap output.

Important symbols/configuration: mode `RING_BUFFER_OVERWRITE`, name `"overwrite-mmap"`, output `RING_BUFFER_MMAP`.

Dependencies: shared template.

Integration role: concrete overwrite+mmap transport registration.

Risks: overwrite semantics affect data loss behavior, but that logic lives in the ring buffer library/template.

Study notes: this is another macro-only build variant.

## `sources/lttng-modules/src/lttng-ring-buffer-client-overwrite.c`
Purpose: template instantiation for overwrite-mode relay transport with splice output.

Important symbols/configuration: mode `RING_BUFFER_OVERWRITE`, name `"overwrite"`, output `RING_BUFFER_SPLICE`.

Dependencies: shared template.

Integration role: concrete overwrite transport registration used by channel creation when requested by name.

Risks: same as other wrappers.

Study notes: together, the four wrapper files define the user-visible transport matrix.

## `sources/lttng-modules/src/lttng-ring-buffer-client.h`
Purpose: master template implementing recorder-channel transport operations on top of the lib ring buffer.

Important symbols/configuration: defines on-disk packet header layout (`struct packet_header`), per-event header encoding (`compact` vs `large`), `record_header_size()`, `lttng_write_event_header[_slow]()`, transport callbacks for reserve/commit/write, and `lttng_relay_transport` registration.

Dependencies: lib ring buffer API, trace clock, channel/event/context internals, transport registry in `lttng-events.c`, and compile-time mode/output macros from wrapper `.c` files.

Integration role: this is the actual data-plane implementation for normal tracing channels. `lttng_channel_buffer_create()` binds session channels to this transport’s `channel_create`, and recorder fast paths use its `event_reserve/write/commit`.

Risks: ABI-sensitive packet and event header layout must remain consistent with trace readers; header mode selection depends on event count thresholds (`<31` compact else large); reservation path manipulates per-CPU state and must always pair `get_cpu/put_cpu`.

Study notes: if studying trace binary format, focus on `packet_header`, `record_header_size()`, and `lttng_write_event_header()`. The rest is transport plumbing.

## `sources/lttng-modules/src/lttng-ring-buffer-event-notifier-client.c`
Purpose: template instantiation for the event-notifier ring buffer transport.

Important symbols/configuration: sets discard mode, name `"event-notifier"`, and output `RING_BUFFER_NONE`.

Dependencies: shared event-notifier client template.

Integration role: registers the `"relay-event-notifier"` transport consumed by `lttng_event_notifier_group_create()`.

Risks: semantics come from the included template.

Study notes: only meaningful together with `lttng-ring-buffer-event-notifier-client.h`.

## `sources/lttng-modules/src/lttng-ring-buffer-event-notifier-client.h`
Purpose: transport template for event notifier notifications, using a per-channel/global buffer and a minimal record header carrying payload length.

Important symbols/configuration: `struct event_notifier_record_header { u32 payload_len; }`; `client_record_get()` parses records for readers; `lttng_write_event_notifier_header()` writes payload size; `lttng_packet_avail_size()` supports metadata-like packet space queries.

Dependencies: lib ring buffer API, LTTng transport registry, notifier-group object, and generic buffer read/write helpers.

Integration role: backing storage for notifications emitted by event notifier events. Unlike normal trace data, there is no timestamped packet schema and most introspection callbacks return `-ENOSYS`.

Risks: many stream metadata callbacks intentionally unsupported; consumers must rely on record parsing rather than normal packet metadata. Buffer is per-channel and writer-wakeup based, so behavior differs from recorder transports.

Study notes: focus on how much simpler the wire format is compared with normal trace packets: just a length-prefixed payload in a global channel.

## `sources/lttng-modules/src/lttng-ring-buffer-metadata-client.c`
Purpose: template instantiation for the metadata channel transport with splice output.

Important symbols/configuration: discard mode, name `"metadata"`, output `RING_BUFFER_SPLICE`.

Dependencies: shared metadata client template.

Integration role: provides one concrete transport used for session metadata channels.

Risks: logic lives in the template.

Study notes: pair with the metadata client header.

## `sources/lttng-modules/src/lttng-ring-buffer-metadata-client.h`
Purpose: transport template for streaming session metadata cache contents through a ring buffer.

Important symbols/configuration: `struct metadata_packet_header` matches TSDL/CTF metadata packet format; `client_buffer_begin()` stamps UUID and CTF version based on `session->priv->output_format`; `lttng_packet_avail_size()` supports incremental metadata output; record header size is zero because metadata is treated as raw packet payload.

Dependencies: session metadata cache, ring buffer API, transport registry, and output-format constants for CTF 1.8 vs CTF 2.

Integration role: the sink side for `lttng_metadata_output_channel()` in `lttng-events.c`. Session metadata cache is the channel private payload passed to `channel_create()`.

Risks: packet header fields are ABI-visible to readers; many packet metadata callbacks are unimplemented (`-ENOSYS`), so this transport assumes dedicated metadata-reading semantics; content/packet sizes are finalized in bits and must match reader expectations.

Study notes: unlike normal event channels, metadata packets do not use event headers at all. The important bridge is session metadata cache -> ring buffer packet.

## `sources/lttng-modules/src/lttng-ring-buffer-metadata-mmap-client.c`
Purpose: template instantiation for the metadata channel transport with mmap output.

Important symbols/configuration: name `"metadata-mmap"` and `RING_BUFFER_OUTPUT_TEMPLATE=RING_BUFFER_MMAP`.

Dependencies: shared metadata client template.

Integration role: mmap-capable metadata transport variant.

Risks: no unique logic here.

Study notes: macro-only wrapper.

## `sources/lttng-modules/src/lttng-statedump-impl.c`
Purpose: emits a snapshot of kernel state into trace events when a session starts or on explicit statedump.

Important symbols/configuration: defines many `LTTNG_DEFINE_TRACE()` providers (`process_state`, namespace dumps, interrupts, block devices, network interfaces, statedump start/end); `do_lttng_statedump()` orchestrates enumeration; per-CPU delayed work ensures every online CPU passes through a quiescent syscall-mode point.

Dependencies: heavy kernel introspection APIs across tasks, namespaces, fds, IRQs, block devices, net devices, and CPU topology, plus version-conditional wrappers for evolving kernel structs.

Integration role: called from `lttng_session_enable()` and `lttng_session_statedump()` in `lttng-events.c`. It produces trace records through ordinary LTTng tracepoint events, so statedump content is part of the same trace stream.

Risks: broad kernel-version compatibility surface; many enumeration paths run under RCU/task locks and must avoid sleeping incorrectly; block device and network enumeration have multiple kernel-version branches that are easy to regress.

Study notes: understand it as a tracepoint provider plus orchestrator. The exported entry is simple (`lttng_statedump_start()`), but the file is mostly compatibility-heavy enumeration code.

## `sources/lttng-modules/src/lttng-string-utils.c`
Purpose: utility routines for star-only glob pattern detection and matching.

Important symbols/configuration: `strutils_is_star_glob_pattern()`, `strutils_is_star_at_the_end_only_glob_pattern()`, `strutils_star_glob_match()`, and callback-driven `strutils_star_glob_match_char_cb()`.

Dependencies: only basic types and compiler wrappers; no tracing-specific dependencies beyond exported header types.

Integration role: used by enabler matching in `lttng-events.c` to support wildcard tracepoint/syscall selection.

Risks: matcher only supports `*` and `\` escaping, not `?` or character classes; retry-based algorithm is correct for the supported grammar but behavior must not be generalized mentally to full glob syntax.

Study notes: `strutils_star_glob_match_char_cb()` is reusable because it operates via callbacks, not direct strings.

## `sources/lttng-modules/src/lttng-syscalls-entry-compat-table.c`
Purpose: generates compat syscall-entry tracepoint declarations and lookup table entries from instrumentation headers.

Important symbols/configuration: macro remapping prefixes events with `compat_syscall_entry_`; `TP_PROBE_CB` is hijacked to `syscall_entry_event_probe`; exported table is `compat_sc_table`.

Dependencies: preprocessed syscall description headers under `instrumentation/syscalls/`, tracepoint macro framework, and `lttng-syscalls.h`.

Integration role: one of the generated metadata/data tables used by LTTng syscall instrumentation to map syscall numbers to probe functions, fields, and descriptors for compat ABI entry events.

Risks: macro-heavy code is brittle and depends on include ordering and reset headers; bugs here usually manifest as missing/incorrect generated symbols rather than readable logic errors.

Study notes: treat this as code generation in C-preprocessor form, not hand-written runtime logic.

## `sources/lttng-modules/src/lttng-syscalls-entry-table.c`
Purpose: native syscall-entry analogue of the compat table generator.

Important symbols/configuration: prefixes events with `syscall_entry_`; exports `sc_table`; uses `syscall_entry_event_probe` callback.

Dependencies: same generation pipeline as the compat version, but includes native syscall descriptor headers.

Integration role: primary syscall-entry mapping table for native ABI tracing.

Risks: same macro-generation fragility; array indices assume syscall numbers align with included header definitions.

Study notes: compare with the compat file to see the minimal differences: naming/prefix and exported table symbol.

## `sources/lttng-modules/src/lttng-syscalls-enum.c`
Purpose: emits only enum type definitions used by syscall tracepoints.

Important symbols/configuration: neutralizes tracepoint event/class macros, defines `LTTNG_TRACEPOINT_TYPE_DEFINE_EXPORT`, and keeps `SC_LTTNG_TRACEPOINT_ENUM`.

Dependencies: syscall instrumentation headers and core tracepoint enum macros.

Integration role: centralizes generated enum type export so entry/exit table generators do not each instantiate them redundantly.

Risks: entirely preprocessor-driven; accidental macro drift against the syscall headers would silently change exported enum definitions.

Study notes: this is a build artifact source more than runtime code.

## `sources/lttng-modules/src/lttng-syscalls-exit-compat-table.c`
Purpose: generates compat syscall-exit tracepoint declarations and number-to-entry mapping.

Important symbols/configuration: prefixes events with `compat_syscall_exit_`; `TP_PROBE_CB` becomes `syscall_exit_event_probe`; exported table is `compat_sc_exit_table`.

Dependencies: same syscall header generation path as the entry tables.

Integration role: compat ABI exit-event lookup for syscall tracing.

Risks: same macro brittleness; exit argument-selection macros differ from entry (`sc_out`, `sc_inout`, `sc_exit`), so mistakes change payload shape.

Study notes: the key difference from entry generation is field selection and callback function.

## `sources/lttng-modules/src/lttng-syscalls-exit-table.c`
Purpose: native syscall-exit table generator.

Important symbols/configuration: prefixes `syscall_exit_`; exports `sc_exit_table`; binds `syscall_exit_event_probe`.

Dependencies: native syscall instrumentation headers and LTTng tracepoint codegen macros.

Integration role: native ABI exit-event number mapping for syscall instrumentation.

Risks: same as the other syscall table files; since the table is `static const` internally and then wrapped in exported `sc_exit_table`, symbol naming matters.

Study notes: another preprocessor-driven generated table, best understood alongside the entry/native and compat variants.

## `sources/lttng-modules/src/lttng-syscalls-extractor.c`
Purpose: debugfs helper module that dumps kernel `syscall_metadata` to a text file.

Important symbols/configuration: compile-time hard requirements on `CONFIG_FTRACE_SYSCALLS`, `CONFIG_KALLSYMS_ALL`, and `CONFIG_DEBUG_FS`; resolves `__start_syscalls_metadata` and `__stop_syscalls_metadata` with `wrapper_kallsyms_lookup_name()`; `lse_debug_show()` prints syscall name, number, arg count, arg types, and names.

Dependencies: kernel debugfs, `trace/syscall.h`, kallsyms wrapper, seq_file, and architecture syscall numbering.

Integration role: offline/introspection utility, not part of normal tracing fast paths. It exposes kernel syscall metadata under `debugfs/lttng/syscalls-extractor`.

Risks: depends on kallsyms visibility and internal kernel metadata symbol names; output format is ad hoc text, so tooling consuming it must tolerate change.

Study notes: this file is a research aid for syscall metadata generation, useful for understanding where the syscall instrumentation headers ultimately derive their shapes.
