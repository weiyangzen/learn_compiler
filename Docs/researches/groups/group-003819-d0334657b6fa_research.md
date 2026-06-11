## `sources/bpf-next/include/linux/tpm.h`
- Purpose: core internal TPM header for Linux TPM 1.2/2.0 support; defines chip state, command buffer helpers, TPM2 constants, and feature-gated APIs used by transport drivers and higher TPM services.
- Important symbols/configuration: `struct tpm_chip` is the main runtime object with device nodes, ops lock, event log state, timeout/duration caches, PCR bank metadata, command attribute table, locality, and optional HMAC session state under `CONFIG_TCG_TPM2_HMAC`. `struct tpm_class_ops` abstracts bus-specific I/O (`send`, `recv`, `cancel`, locality, clock control). `struct tpm_buf` is the command builder/parser. Many enums mirror TPM2 spec values for algorithms, handles, return codes, command codes, attributes, and timings.
- Dependencies: kernel device/core headers, ACPI, hwrng, crypto hash/AES metadata, and config flags `CONFIG_TCG_TPM`, `CONFIG_TCG_TPM2_HMAC`, `CONFIG_ACPI`.
- Integration role: this is the shared ABI between TPM core code and TPM bus drivers; inline helpers like `tpm_ret_to_err()`, `tpm2_handle_mso()`, `tpm_is_firmware_upgrade()`, and auth/session append helpers shape how command marshaling and error normalization happen across the stack.
- Risks: many structures are wire-format-sensitive (`__packed`, big-endian `tpm_header`); stale `TPM_MAX_HASHES` must track `enum tpm_algorithms`; the disabled-config stubs silently return `-ENODEV`/`NULL`; `tpm_ret_to_err()` intentionally collapses many TPM errors to `-EPERM`, so callers needing precise TPM RCs must preserve raw status.
- Study notes: follow `tpm_chip.ops` ownership rules around `ops_sem`; `tpm_buf` helpers and auth-session helpers are the most reusable surface; `groups[3 + TPM_MAX_HASHES]` shows sysfs exposure depends on active PCR banks.

## `sources/bpf-next/include/linux/tpm_command.h`
- Purpose: legacy TPM 1.2 command/tag constants used by older TPM command builders.
- Important symbols/configuration: request/response tags (`TPM_TAG_*`), ordinals for `GETRANDOM`, auth sessions (`OSAP`, `OIAP`), and sealing commands; `SRKHANDLE` and `TPM_NONCE_SIZE`.
- Dependencies: none beyond standard preprocessing; this is a pure constant header.
- Integration role: complements `tpm.h` for TPM 1.2 paths where commands are identified by ordinal rather than TPM2 command codes.
- Risks: values are bare integers, not typed enums; easy to mix with TPM2 constants if call sites are not clearly version-gated.
- Study notes: treat this as a spec mirror for old code, not a new abstraction layer.

## `sources/bpf-next/include/linux/tpm_eventlog.h`
- Purpose: defines TPM/TCG event log record formats and includes an inline parser for TPM2 event sizes.
- Important symbols/configuration: event structs for TCPA/EFI/TCG formats (`tcpa_event`, `tcg_pcr_event`, `tcg_pcr_event2_head`, `tcg_efi_specid_event_head`); `__calc_tpm2_event_size()` walks digest lists using the Spec ID header’s algorithm table.
- Dependencies: includes `linux/tpm.h`; optional endianness handling via `CONFIG_PPC64`; optional platform remap hooks via `TPM_MEMREMAP`/`TPM_MEMUNMAP`.
- Integration role: lets firmware log readers validate and step through variable-length TPM2 entries without hardcoding digest sizes.
- Risks: parser handles potentially malformed byte streams and must avoid over-trusting header content; `memcmp(..., sizeof(TCG_SPECID_SIG))` includes the trailing NUL from the macro literal, so callers must provide exact in-memory layout; mapping/unmapping logic depends on correct platform overrides.
- Study notes: the first event is treated as mandatory Spec ID metadata; unrecognized digest algorithms make the whole event unparseable and return size 0.

## `sources/bpf-next/include/linux/tpm_svsm.h`
- Purpose: helper types and inline marshal/unmarshal logic for AMD SVSM vTPM hypercall protocol.
- Important symbols/configuration: fixed buffer cap `SVSM_VTPM_MAX_BUFFER`; request/response structs for generic and `TPM_SEND_COMMAND` traffic; `svsm_vtpm_cmd_request_fill()` and `svsm_vtpm_cmd_response_parse()`.
- Dependencies: errno/string/types only; no TPM core dependency here.
- Integration role: small transport shim for guests speaking the AMD SVSM-defined vTPM protocol, likely below normal TPM command submission.
- Risks: structs are wire-format-sensitive and `svsm_vtpm_cmd_request` is `__packed`; inline code writes raw little-endian/native `u32` fields without explicit conversion, so protocol endianness assumptions are baked in; response parser trusts `resp->buf_size` enough to compare against max before copying.
- Study notes: command number `8` is hardcoded as `TPM_SEND_COMMAND`; size checks are the main safety feature in this header.

## `sources/bpf-next/include/linux/trace.h`
- Purpose: small top-level tracing API for trace exports and trace-array printing helpers.
- Important symbols/configuration: `struct trace_export` describes an external consumer of ftrace output; `TRACE_EXPORT_*` flags select what to export. Under `CONFIG_TRACING`, helpers exist to register exports, print into a named trace array, and manage osnoise hooks.
- Dependencies: relies on tracing core types like `struct trace_array`; config-gated.
- Integration role: extension point for routing ftrace output beyond the default ring buffer and for writing ad hoc strings into specific tracing instances.
- Risks: no-op or `-EINVAL` stubs under !`CONFIG_TRACING` can hide missing tracing support at build time; export callback receives raw trace bytes, so format compatibility matters.
- Study notes: `trace_array_puts()` preserves callsite IP via `_THIS_IP_`; `register_ftrace_export()` is the main opt-in hook.

## `sources/bpf-next/include/linux/trace_clock.h`
- Purpose: declares tracing clock backends with different monotonicity/scalability tradeoffs.
- Important symbols/configuration: `trace_clock_local()`, `trace_clock()`, `trace_clock_jiffies()`, `trace_clock_global()`, `trace_clock_counter()`.
- Dependencies: `asm/trace_clock.h` plus basic compiler/types headers.
- Integration role: shared timestamp source declarations for tracing subsystems and architecture-specific implementations.
- Risks: semantics differ substantially between clocks; callers must choose based on ordering guarantees vs overhead.
- Study notes: header comment captures intended tradeoff model: local, medium, global.

## `sources/bpf-next/include/linux/trace_events.h`
- Purpose: central internal API for trace events, event files, dynamic events, formatting helpers, trigger logic, and BPF/perf integration.
- Important symbols/configuration: `struct trace_entry`, `trace_iterator`, `trace_event`, `trace_event_call`, `trace_event_class`, `trace_event_file`, `trace_event_buffer`, `dynevent_cmd`, and synth/kprobe event helpers. Numerous config gates: `CONFIG_PERF_EVENTS`, `CONFIG_DYNAMIC_EVENTS`, `CONFIG_BPF_EVENTS`, `CONFIG_HIST_TRIGGERS`.
- Dependencies: ring buffer, `trace_seq`, tracepoints, perf, BPF, percpu, IRQ state, eventfs-visible event file concepts.
- Integration role: this is the glue between raw tracepoints, event class metadata, ring-buffer reservation/commit, text formatting, filters/triggers, perf delivery, and BPF programs attached to trace events.
- Risks: extensive lifetime and refcount complexity (`module` vs dynamic refcount, RCU-visible `prog_array`, event file flags); many inline fast paths assume concurrent flag reads are “good enough”; custom/dynamic event APIs are string-command based and easy to misuse.
- Study notes: focus first on `trace_event_call` and `trace_event_file`; `trace_trigger_soft_disabled()` is a good example of fast-path flag screening before heavier trigger/filter work; BPF attachment helpers are fully stubbed out when disabled.

## `sources/bpf-next/include/linux/trace_printk.h`
- Purpose: tracing-specific lightweight debug print API for writing formatted strings or constant strings into ftrace buffers.
- Important symbols/configuration: `trace_printk`, `do_trace_printk`, `trace_puts`, `ftrace_vprintk`, tracing enable/disable controls, snapshot helpers, and dump modes. Constant-format strings are stored in `__trace_printk_fmt` sections for binary trace decoding.
- Dependencies: compiler attributes, `_THIS_IP_`, stringification, `CONFIG_TRACING`.
- Integration role: developer-facing instrumentation path for transient debugging, separate from normal printk and wired into tracing infrastructure.
- Risks: intended only for debugging; leaving these in production code consumes extra memory and trace infrastructure. Macro behavior differs for constant vs non-constant strings and for zero-arg vs formatted use.
- Study notes: `trace_printk()` optimizes one-string/no-args cases into `trace_puts()`; disabled-config versions compile away to stubs.

## `sources/bpf-next/include/linux/trace_recursion.h`
- Purpose: recursion-detection helpers for tracing/ftrace paths, including context-sensitive bits for NMI/IRQ/softirq/normal execution.
- Important symbols/configuration: bit layout in `current->trace_recursion`, `trace_test_and_set_recursion()`, `trace_clear_recursion()`, and ftrace wrappers `ftrace_test_recursion_trylock()` / `_unlock()`. Optional features: `CONFIG_FTRACE_RECORD_RECURSION`, `CONFIG_FTRACE_VALIDATE_RCU_IS_WATCHING`.
- Dependencies: interrupt context helpers, scheduler `current`, preemption control.
- Integration role: protects tracing from self-recursion and tracks transition cases where interrupt context changes before `preempt_count` is updated.
- Risks: correctness depends on bit ordering and preemption assumptions; misuse outside promised contexts could leave bits set or preemption disabled; transition-bit logic intentionally allows a one-level escape hatch.
- Study notes: `TRACE_CONTEXT_BITS` and start offsets (`TRACE_FTRACE_START`, `TRACE_LIST_START`, `TRACE_EVENT_START`) explain the packed bit layout.

## `sources/bpf-next/include/linux/trace_remote.h`
- Purpose: API for registering a remote trace source that Tracefs can expose and control.
- Important symbols/configuration: `struct trace_remote_callbacks` with lifecycle hooks for init, trace buffer load/unload, tracing enable, per-CPU page swapping/reset, and per-event enable. Registration/allocation helpers: `trace_remote_register()`, `trace_remote_alloc_buffer()`, `trace_remote_free_buffer()`.
- Dependencies: dcache, ring buffer, remote event definitions.
- Integration role: abstracts a non-local or non-standard producer behind Tracefs semantics so it looks like a trace buffer plus event set.
- Risks: callback contract is stateful and ordering-sensitive; comments imply Tracefs owns access timing, so implementers must match buffer lifetime and per-CPU reader-page behavior precisely.
- Study notes: buffer management is explicit rather than hidden; `enable_event` works by numeric event ID.

## `sources/bpf-next/include/linux/trace_remote_event.h`
- Purpose: schema for describing remote trace event payloads and print behavior.
- Important symbols/configuration: `struct remote_event_hdr` with event `id`; `struct remote_event` with name, enable state, field metadata, print format, and custom printer; `REMOTE_EVENT_FORMAT()` macro to build packed-ish event structs with a common header.
- Dependencies: forward declarations for tracing metadata/formatting types.
- Integration role: event descriptor table paired with `trace_remote_register()` so Tracefs can enumerate and format remote events.
- Risks: `REMOTE_EVENT_NAME_MAX` is fixed at 30; `print_fmt` and `fields` must stay consistent with the actual payload layout.
- Study notes: `RE_STRUCT` / `re_field` are formatting macros likely intended for declarative event definitions.

## `sources/bpf-next/include/linux/trace_seq.h`
- Purpose: bounded formatting buffer abstraction used heavily by trace output paths.
- Important symbols/configuration: `struct trace_seq` wraps `seq_buf` plus `readpos`, overflow state, and an 8 KiB fixed backing store. Inline helpers initialize, query used size, get write pointer, detect overflow, and pop characters.
- Dependencies: `seq_buf`, page-size-related asm header, `CONFIG_TRACING` for the richer API.
- Integration role: standard scratch buffer for assembling human-readable trace output before copying to seq files or userspace.
- Risks: callers must use `trace_seq_used()` instead of raw `seq.len` because overflow can make `len` exceed actual buffer capacity; disabled-config stubs silently do nothing.
- Study notes: buffer size is deliberately fixed and shared across formatting helpers; overflow handling is part of the API contract.

## `sources/bpf-next/include/linux/tracefs.h`
- Purpose: Tracefs and eventfs file/directory creation API for tracing subsystems.
- Important symbols/configuration: eventfs callback/release typedefs, `struct eventfs_entry`, directory creation/removal helpers, `tracefs_create_file/dir/remove`, instance-directory creation, and `tracefs_initialized()`. Entire API exists only under `CONFIG_TRACING`.
- Dependencies: VFS types, seq_file, internal eventfs inode type.
- Integration role: filesystem-facing control plane for tracing instances, events, and dynamic per-file behavior.
- Risks: `eventfs_callback` runs under internal eventfs locks and explicitly must not re-enter tracefs/eventfs code, or deadlock risk arises; dynamic file creation means file ops/data lifetime must be handled carefully.
- Study notes: eventfs is callback-driven rather than static dentries; that is important for large event trees.

## `sources/bpf-next/include/linux/tracepoint-defs.h`
- Purpose: minimal tracepoint type definitions for code that should not pull in full tracepoint machinery.
- Important symbols/configuration: `struct tracepoint`, `tracepoint_func`, `tracepoint_ext`, flag-print mapping structs, `tracepoint_ptr_t` relocation abstraction, `struct bpf_raw_event_map`, `DECLARE_TRACEPOINT`, and `tracepoint_enabled()`.
- Dependencies: atomics, static keys, optional prel32 relocation support.
- Integration role: shared low-level metadata for tracepoint declaration, static-key gating, BPF raw tracepoint mapping, and header-safe enable checks.
- Risks: direct tracepoint calling from headers is discouraged; consumers should only use `tracepoint_enabled()` and out-of-line wrappers to avoid code bloat and side effects.
- Study notes: `tracepoint_enabled(tp)` compiles to a static-branch test only when `CONFIG_TRACEPOINTS` is enabled.

## `sources/bpf-next/include/linux/tracepoint.h`
- Purpose: full tracepoint registration, synchronization, macro generation, and definition framework.
- Important symbols/configuration: probe registration APIs, module iteration helpers, unregister synchronization (`tracepoint_synchronize_unregister()`), faultable/non-faultable grace-period helpers, and the large macro system for `DECLARE_TRACE*`, `DEFINE_TRACE*`, and `TRACE_EVENT` fallback declarations.
- Dependencies: SRCU, RCU, static calls, tracepoint-defs, modules, SMP.
- Integration role: generates the actual tracepoint callsites, static keys, iterator functions, static-call trampolines, module export symbols, and string registration support used by the trace event system.
- Risks: heavy macro metaprogramming means behavior changes significantly with config (`CONFIG_TRACEPOINTS`, `CONFIG_HAVE_STATIC_CALL`, syscall tracepoints); unregister safety depends on correct grace-period choice for faultable vs atomic tracepoints.
- Study notes: `__DECLARE_TRACE_COMMON` and `__DEFINE_TRACE_EXT` are the core expansion points; `tracepoint_string()` exists purely to preserve constant-string decoding for userspace readers of binary traces.

## `sources/bpf-next/include/linux/transport_class.h`
- Purpose: generic transport-class framework layered on the device model and attribute containers.
- Important symbols/configuration: `struct transport_class`, `struct anon_transport_class`, `struct transport_container`, declaration macros, and helpers to register/unregister devices and containers.
- Dependencies: device core, `attribute_container`, BUG helpers.
- Integration role: provides a reusable way for subsystems to attach transport-specific attributes and lifecycle hooks to devices.
- Risks: `transport_container_unregister()` BUGs if attribute-container unregistration reports failure, so misuse becomes fatal; macros instantiate global structs directly.
- Study notes: distinction is between named transport classes and anonymous match-based containers.

## `sources/bpf-next/include/linux/ts-nbus.h`
- Purpose: tiny interface for a `ts_nbus` transport with 8-bit addresses and 16-bit values.
- Important symbols/configuration: opaque `struct ts_nbus`, plus `ts_nbus_read()` and `ts_nbus_write()`.
- Dependencies: implicit dependence on integer typedefs from included compilation context; the header itself does not include `types.h`.
- Integration role: pure forward API for an NBUS-backed touchscreen or sensor-style subsystem.
- Risks: missing direct type includes means include-order matters; no semantics are documented for endianness or bus locking.
- Study notes: this is only an interface declaration, so real behavior must be learned from implementations.

## `sources/bpf-next/include/linux/tsacct_kern.h`
- Purpose: taskstats/accounting kernel hooks, with config-based stubs.
- Important symbols/configuration: `bacct_add_tsk()` under `CONFIG_TASKSTATS`; `xacct_add_tsk()`, `acct_update_integrals()`, `acct_account_cputime()`, `acct_clear_integrals()` under `CONFIG_TASK_XACCT`.
- Dependencies: `linux/taskstats.h`.
- Integration role: lets generic task lifecycle/accounting code call into taskstats features without scattering ifdefs.
- Risks: disabled configs turn calls into no-ops, so functionality disappears silently unless callers depend on return values elsewhere.
- Study notes: useful mainly as a build-time abstraction boundary.

## `sources/bpf-next/include/linux/tsm-mr.h`
- Purpose: confidential-computing measurement-register abstraction, mainly for sysfs exposure and update hooks.
- Important symbols/configuration: `struct tsm_measurement_register` describes one MR with name, cached value, flags, and optional hash algorithm; flag set includes readability, writability, liveness, and “no hash”. `struct tsm_measurements` bundles an MR array with `refresh` and `write` callbacks. `TSM_MR_()` macro fills common hash-backed fields.
- Dependencies: `crypto/hash_info.h` for digest sizes and `enum hash_algo`.
- Integration role: common representation for architecture-specific measurement registers used by TSM code to build sysfs attribute groups.
- Risks: lifetime requirements are explicit: `mr_name` and `mr_value` must remain valid while in use; live registers require cache refresh discipline; `write()` semantics are architecture-defined and not always simple overwrite.
- Study notes: `tsm_mr_create_attribute_group()`/`_free_attribute_group()` are the key consumers of this metadata.

## `sources/bpf-next/include/linux/tsm.h`
- Purpose: top-level Trusted Security Module / attestation report interface for confidential-computing guest drivers and optional PCI-facing devices.
- Important symbols/configuration: report input/output caps (`TSM_REPORT_INBLOB_MAX`, `TSM_REPORT_OUTBLOB_MAX`), privilege-level limit, `struct tsm_report_desc`, `struct tsm_report`, attribute enums, `struct tsm_report_ops`, and `struct tsm_dev`.
- Dependencies: sizes, types, UUIDs, device core; optional `pci_tsm_ops` forward declaration.
- Integration role: standardizes report generation and configfs/sysfs-visible report attributes so one backend (`sev-guest`, `tdx-guest`, etc.) can register at a time while optional PCI TSM devices are tracked separately.
- Risks: output blobs can be very large (up to 16 MiB), so allocation/ownership matters; visibility callbacks imply per-backend schema differences; only one report backend is expected, so registration conflicts matter.
- Study notes: `DEFINE_FREE(put_tsm_dev, ...)` provides scoped device-release support; report ops expose both generation behavior and attribute visibility policy.

## `sources/bpf-next/include/linux/tty.h`
- Purpose: central TTY runtime-state header defining `struct tty_struct`, helpers, flags, and many core TTY APIs.
- Important symbols/configuration: macros for termios control chars and flag tests; `struct tty_struct` holds device, driver/port pointers, ldisc state, multiple locks, termios, flow-control state, process-group/session tracking, link to pty peer, work items, buffers, and file-open tracking. Config-gated stubs exist under !`CONFIG_TTY`.
- Dependencies: FS, major numbers, termios, workqueues, tty driver/ldisc/port headers, locks, list primitives, UAPI tty definitions.
- Integration role: this is the shared object every tty core path, line discipline, and low-level driver manipulates while a tty is open.
- Risks: many locks with different scopes (`ldisc_sem`, `legacy_mutex`, `termios_rwsem`, flow/control spinlocks) make ordering critical; several fields are documented as historical or internal-only; the structure is `__randomize_layout`, so source users must access by name only.
- Study notes: the long struct comment is part of the API contract; understand `tty_struct` vs persistent `tty_port` lifetime separation before reading implementations.

## `sources/bpf-next/include/linux/tty_buffer.h`
- Purpose: low-level flip-buffer queue structures used to stage received tty input before ldisc processing.
- Important symbols/configuration: `struct tty_buffer` with data/flag storage, read/commit cursors, and unioned linkage for active vs free lists; `struct tty_bufhead` tracks head/tail, workqueue, lock, free list, and memory accounting. Flag constants `TTY_NORMAL`, `TTY_BREAK`, `TTY_FRAME`, `TTY_PARITY`, `TTY_OVERRUN`.
- Dependencies: atomics, llist, mutex, workqueue.
- Integration role: owned by `tty_port.buf`; forms the buffering layer between drivers receiving bytes and line disciplines consuming them.
- Risks: flag buffer presence is conditional (`bool flags`), so accessors must respect layout; commit/lookahead/read indices allow partial consumption and need careful update discipline.
- Study notes: `char_buf_ptr()` and `flag_buf_ptr()` show the packed storage layout: character bytes first, then optional flags.

## `sources/bpf-next/include/linux/tty_driver.h`
- Purpose: low-level tty driver API and driver object definition.
- Important symbols/configuration: driver flags (`TTY_DRIVER_*`), driver type/subtype enums, exhaustive `struct tty_operations` contract, and `struct tty_driver` with device-numbering, termios defaults, arrays for tty/port/termios storage, workqueue, and ops.
- Dependencies: export/fs/kref/list/cdev/uaccess/termios/seq_file.
- Integration role: formal interface between tty core and hardware/virtual tty drivers; registration functions expose drivers into `/dev`, sysfs, and `/proc/tty`.
- Risks: many ops have precise sleep/locking requirements documented inline; writable drivers need `write` and usually `write_room`; dynamic device vs static array modes materially change lifetime and storage responsibilities.
- Study notes: the comments are the real contract; `tty_alloc_driver()` plus `tty_set_operations()` plus `tty_register_driver()` is the standard bring-up sequence.

## `sources/bpf-next/include/linux/tty_flip.h`
- Purpose: helper API for feeding received data into tty flip buffers and pushing it to the line discipline.
- Important symbols/configuration: room/space helpers, `__tty_insert_flip_string_flags()`, `tty_prepare_flip_string()`, `tty_flip_buffer_push()`, plus inline convenience wrappers for fixed-flag, per-byte-flag, single-char, and normal-string insertion.
- Dependencies: tty buffer and tty port headers.
- Integration role: driver-side receive path helper layer, typically called from interrupt or bottom-half receive handlers.
- Risks: `tty_insert_flip_char()` fast path depends on current tail buffer having enough space and matching flag mode; fallback goes through slower general insertion; callers still need to push the buffer.
- Study notes: `TTY_NORMAL` is the common flag; `lookahead` and ldisc flow-control behavior live below this surface.

## `sources/bpf-next/include/linux/tty_ldisc.h`
- Purpose: line-discipline framework definitions, including the custom `ld_semaphore` and ldisc operation table.
- Important symbols/configuration: `struct ld_semaphore` plus acquire/release APIs; `struct tty_ldisc_ops` documenting user-facing and driver-facing callbacks; `struct tty_ldisc`; registration and switching functions.
- Dependencies: fs, wait queues, atomics, lists, lockdep, seq_file.
- Integration role: pluggable protocol layer between tty core and low-level drivers, handling canonical mode, packetization, PPP/SLIP-like disciplines, etc.
- Risks: read/write/poll/ioctl and receive callbacks can run under different contexts; comments clearly separate `[TTY]` vs `[DRV]` entry points, and mixing assumptions will cause bugs. Include-order and locking around ldisc changes are especially delicate.
- Study notes: `receive_buf2()` is the preferred receive hook for automatic flow control; `lookahead_buf()` exists for urgent characters that should bypass buffering latency.

## `sources/bpf-next/include/linux/tty_port.h`
- Purpose: persistent per-port state and helpers shared by many tty drivers.
- Important symbols/configuration: `struct tty_port_operations`, `struct tty_port_client_operations`, and `struct tty_port` with flip buffer, backpointers to current tty, lifetime/refcounting, open waits, modem-status waits, xmit buffers/FIFO, and flags. Numerous inline flag accessors cover initialized/suspended/active/CTS/CD/kernel-opened state.
- Dependencies: kfifo, kref, mutex, tty buffer, wait queues.
- Integration role: decouples long-lived port/device state from transient `tty_struct` state and offers common helpers for open/close/hangup/device registration.
- Risks: port->tty mapping is not lifetime-stable across hangups; callers must use `tty_port_tty_get()` rather than dereferencing directly. Multiple lock domains (`lock`, `mutex`, `buf_mutex`) and refcounting complicate teardown.
- Study notes: `tty_port_open()`/`close()`/`hangup()` are the high-value helpers; `tty_port_default_client_ops` provides the normal bridge into tty/ldisc receive handling.

## `sources/bpf-next/include/linux/turris-omnia-mcu-interface.h`
- Purpose: protocol constants and inline transport helpers for the Turris Omnia MCU I2C command interface.
- Important symbols/configuration: large enums for command IDs, flashing subcommands, status bits, features, extended status/control bits, interrupt bits, LED-mode/state encodings, poweroff/USB OVC settings. Inline I/O helpers marshal scalar reads/writes over `omnia_cmd_write_read()`.
- Dependencies: bitfield/bitops, types, unaligned access, byteorder, `struct i2c_client`.
- Integration role: canonical command/bitfield contract shared by MCU drivers and client subsystems interacting with the board controller.
- Risks: feature gating is extensive and encoded only in comments; many commands are only valid for certain firmware feature bits or I2C addresses. Reply-length computation for sparse bitmasks relies on `__fls(mask)` and an `interleaved` mode parameter, so misuse can truncate reads.
- Study notes: helpers consistently use little-endian packing via `put_unaligned_le*` and `le*_to_cpu`; `omnia_cmd_read_bits()` is the main convenience wrapper for status-bit queries.

## `sources/bpf-next/include/linux/turris-signing-key.h`
- Purpose: optional key-subtype interface for Turris device-backed signing keys.
- Important symbols/configuration: under `CONFIG_KEYS`, `struct turris_signing_key_subtype` defines sizes, hash algorithm name, public-key extraction, and signing callback; `turris_signing_key_get_dev()` extracts an associated device from `key->payload.data[1]`; `devm_turris_signing_key_create()` creates/registers the key.
- Dependencies: key management, types, device forward declaration.
- Integration role: bridges Linux keyrings with hardware-backed signing functionality for Turris devices.
- Risks: `turris_signing_key_get_dev()` depends on payload slot layout conventions not documented here; any subtype implementation must keep size fields coherent with callback behavior.
- Study notes: this header is very small but reveals a non-generic payload encoding convention.

## `sources/bpf-next/include/linux/typecheck.h`
- Purpose: compile-time type-checking macros.
- Important symbols/configuration: `typecheck(type, x)`, `typecheck_fn(type, function)`, `typecheck_pointer(x)`.
- Dependencies: GNU C extensions (`typeof`, statement expressions).
- Integration role: lightweight defensive macros used in low-level code to catch type mismatches without runtime cost.
- Risks: GCC/Clang extension dependent; these macros evaluate in expression contexts but are only about type compatibility, not qualifiers or semantic correctness beyond pointer comparability/assignment.
- Study notes: `typecheck()` always returns `1`, enabling use in conditions or arithmetic contexts.

## `sources/bpf-next/include/linux/types.h`
- Purpose: central kernel type aliases and basic structural types beyond UAPI definitions.
- Important symbols/configuration: aliases for kernel scalar types (`size_t`, `ssize_t`, `pid_t`, etc.), 128-bit typedefs when supported, `dma_addr_t`/`phys_addr_t`, `atomic_t`/`atomic64_t`, common list/hlist structs, `struct callback_head`/`rcu_head`, function-pointer typedefs, and `struct rcuwait`.
- Dependencies: `uapi/linux/types.h`; many config gates for width and legacy UID support.
- Integration role: foundational type layer used almost everywhere in kernel code.
- Risks: some definitions intentionally vary with architecture/config (`dma_addr_t`, `phys_addr_t`, `atomic64_t`, `tracepoint_ptr_t` users elsewhere); include consumers must not assume fixed widths except where typedefs guarantee them.
- Study notes: this is not just scalar aliases; it also seeds common intrusive container types and RCU callback structure layout.

## `sources/bpf-next/include/linux/u64_stats_sync.h`
- Purpose: architecture-aware helper for race-safe 64-bit statistics updates/readout, especially on 32-bit systems.
- Important symbols/configuration: `struct u64_stats_sync`, `u64_stats_t`, read/set/add/sub/inc helpers, update-begin/end helpers with optional IRQ save/restore, and fetch-begin/retry reader loops. Behavior bifurcates on `BITS_PER_LONG == 64`.
- Dependencies: seqcount/seqlock, `asm/local64.h` on 64-bit, `string.h` on 32-bit.
- Integration role: common pattern for network and driver stats where readers need tear-free 64-bit snapshots without heavyweight locking.
- Risks: documented usage constraints matter: writer-side mutual exclusion and preemption discipline are mandatory, and several-counter snapshots are not globally consistent. Naming is subtle: the seqcount path is used on 32-bit, while 64-bit is mostly a no-op wrapper around `local64`.
- Study notes: the header comment is unusually strong and should be treated as normative usage guidance.

## `sources/bpf-next/include/linux/u64_stats_sync_api.h`
- Purpose: thin compatibility/include wrapper.
- Important symbols/configuration: only includes `linux/u64_stats_sync.h`.
- Dependencies: `u64_stats_sync.h`.
- Integration role: preserves an include path/API name without adding behavior.
- Risks: none in the header itself.
- Study notes: useful only to locate users of the wrapper vs the real implementation header.

## `sources/bpf-next/include/linux/uacce.h`
- Purpose: kernel API for UACCE accelerator devices and user queues.
- Important symbols/configuration: constants for device naming and queue regions; `struct uacce_qfile_region`, `struct uacce_ops`, `struct uacce_interface`, state enums, `struct uacce_queue`, and `struct uacce_device`. Config-gated public API: `uacce_alloc()`, `uacce_register()`, `uacce_remove()`.
- Dependencies: cdev, UAPI `misc/uacce/uacce.h`, IOMMU SVA types from included compilation context.
- Integration role: standardizes how accelerator drivers expose queue-based hardware resources to userspace with mmap/ioctl/start/stop semantics.
- Risks: queue state/lifetime crosses kernel/userspace/IOMMU domains; region arrays are fixed-size (`UACCE_MAX_REGION == 2`); disabled-config stubs return errors that drivers must handle.
- Study notes: `uacce_interface` is the minimal registration descriptor; queue methods are where device-specific policy lives.

## `sources/bpf-next/include/linux/uaccess.h`
- Purpose: core kernel/user memory access API, from raw copy wrappers to scoped user-access regions and struct-versioning helpers.
- Important symbols/configuration: `copy_from_user()`/`copy_to_user()` and inatomic/raw variants; pagefault disable/enable; nofault copy helpers; `copy_struct_from_user()` / `copy_struct_to_user()` for extensible syscall structs; unsafe/scoped access macros; inline `get_user_inline()` / `put_user_inline()`. Behavior depends heavily on arch hooks from `asm/uaccess.h`.
- Dependencies: cleanup guards, fault injection, instrumentation, speculation barriers, scheduler state, copy-size hardening, and arch-provided user-access primitives.
- Integration role: one of the kernel’s key safety boundaries, centralizing object-size checks, fault handling, zero-padding rules, and fast-path user memory access patterns.
- Risks: semantics differ across helpers: only `copy_from_user()` zero-fills on short copy; inatomic variants require prevalidated access and non-sleeping context; scoped access macros rely on careful label placement and arch ASM-goto wrappers; architecture hooks can radically alter behavior.
- Study notes: `copy_struct_from_user()`/`to_user()` are important modern ABI helpers; `check_copy_size()` and `check_object_size()` integrate hardened usercopy protections.

## `sources/bpf-next/include/linux/ubsan.h`
- Purpose: tiny interface for reporting UBSAN failures when trap-based UBSAN modes are enabled.
- Important symbols/configuration: `report_ubsan_failure(u32 check_type)` returns a string when `CONFIG_UBSAN_TRAP` or `CONFIG_UBSAN_KVM_EL2` is enabled; otherwise inline stub returns `NULL`.
- Dependencies: config only.
- Integration role: lets code ask UBSAN machinery for a failure description in special build modes.
- Risks: disabled builds silently return `NULL`, so callers must handle absence of reporting text.
- Study notes: this is intentionally minimal and build-mode-specific.

## `sources/bpf-next/include/linux/ucopysize.h`
- Purpose: copy-size and object-size hardening helpers used by `uaccess.h` and `uio.h`.
- Important symbols/configuration: `check_object_size()`, compile-time overflow sentinels `__bad_copy_from()` / `__bad_copy_to()`, runtime `copy_overflow()`, and `check_copy_size()`.
- Dependencies: BUG/WARN helpers, optional hardened usercopy static key under `CONFIG_HARDENED_USERCOPY`.
- Integration role: common enforcement layer that combines compiler object-size knowledge, runtime validation, and bug/warn policy before usercopy operations proceed.
- Risks: object-size knowledge is only as good as compiler visibility; constant and non-constant length cases diverge in behavior; overlarge `bytes > INT_MAX` is warned and rejected.
- Study notes: `check_copy_size()` is the main gate used by higher-level copy helpers.

## `sources/bpf-next/include/linux/ucs2_string.h`
- Purpose: function declarations for UCS-2 string length, copy, comparison, and UTF-8 conversion helpers.
- Important symbols/configuration: `ucs2_char_t` typedef and APIs like `ucs2_strlen`, `ucs2_strscpy`, `ucs2_utf8size`, `ucs2_as_utf8`.
- Dependencies: `types.h` and `stddef.h`.
- Integration role: shared encoding utility layer for firmware/filesystem code dealing with UCS-2 strings.
- Risks: UCS-2 is narrower than full Unicode; this header does not document surrogate handling, so callers should not assume UTF-16 semantics from the name alone.
- Study notes: no inline behavior here; treat it as a pure declaration surface.

## `sources/bpf-next/include/linux/udp.h`
- Purpose: internal UDP socket/protocol definitions, helpers, and per-socket state extensions over `inet_sock`.
- Important symbols/configuration: `udp_hdr()`, UDP hash table size constants, `udp_hashfn()`, flag enum and bit helpers, `struct udp_prod_queue`, and `struct udp_sock` with encapsulation hooks, GRO hooks, reader queue, tunnel accounting, and per-socket flags. Static keys expose whether UDP encapsulation paths are globally needed.
- Dependencies: networking core (`inet_sock`, `skbuff`, netns hash), UAPI UDP header, optional IPv6 and UDP tunnel configs.
- Integration role: shared internal contract for UDP protocol implementation, GRO/GSO handling, encapsulation sockets, and hash-table membership.
- Risks: behavior changes with config and socket flags; `udp_unexpected_gso()` contains nuanced policy around fraglist/L4 GSO and tunnel sockets, and callers must honor it to avoid passing unsupported packets upward. Some fields exist only when !`CONFIG_BASE_SMALL`.
- Study notes: `udp_sock` starts with `struct inet_sock` for casting; pay attention to flag accessors and the distinction between per-socket GRO acceptance and global `udp_encap_needed()` fast-path gating.
