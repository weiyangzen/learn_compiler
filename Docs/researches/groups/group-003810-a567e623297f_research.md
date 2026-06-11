## `sources/bpf-next/include/linux/scmi_protocol.h`
- Purpose: primary in-kernel SCMI protocol contract header. It defines protocol-visible data models, protocol op vtables, driver registration types, notification report payloads, and protocol IDs for clients using the ARM SCMI stack.
- Important symbols/configuration: `struct scmi_handle` is the top-level client entrypoint; protocol-specific ops include `scmi_clk_proto_ops`, `scmi_perf_proto_ops`, `scmi_power_proto_ops`, `scmi_sensor_proto_ops`, `scmi_reset_proto_ops`, `scmi_voltage_proto_ops`, `scmi_powercap_proto_ops`, and `scmi_pinctrl_proto_ops`. Many bitfield helpers encode ABI details, e.g. power state macros, sensor config/interval decoding with `FIELD_GET()`, protocol/event enums, and `module_scmi_driver()` / `module_scmi_protocol()` for registration. `CONFIG_ARM_SCMI_PROTOCOL` gates real driver registration vs `-EINVAL` stubs.
- Dependencies/integration/risk/study notes: depends on core kernel types (`device`, `notifier`, `bitfield`) and forward-declared SCMI core objects; integration is explicitly handle-and-ops based, so protocol consumers acquire a protocol then call function pointers instead of linking to concrete implementations. Risks are ABI sensitivity and ownership/lifetime assumptions on returned pointers (`info_get` returns cached protocol-owned descriptors), plus many booleans/bitmasks that must match SCMI spec revisions exactly. Study `scmi_handle`, `scmi_device`, notification registration, and the sensor/perf structs first; they show how the kernel models SCMI as a transport-independent RPC layer.

## `sources/bpf-next/include/linux/scpi_protocol.h`
- Purpose: older SCPI protocol client header, exposing a simpler global ops table for clocks, DVFS, sensors, and power state management.
- Important symbols/configuration: `struct scpi_ops` is the central ABI; `get_scpi_ops()` returns the singleton provider when `CONFIG_ARM_SCPI_PROTOCOL` is reachable, otherwise `NULL`. Data structs are compact wire-adjacent carriers like `scpi_opp`, `scpi_dvfs_info`, and packed `scpi_sensor_info`.
- Dependencies/integration/risk/study notes: integration is global-function-table based instead of SCMI’s per-device/per-protocol handle model, which suggests tighter coupling and less per-instance flexibility. Risks are sparse type safety, implicit lifetime of returned `scpi_dvfs_info *`, and packed layout assumptions. Study as a contrast with SCMI: SCPI exposes fewer abstractions and less explicit protocol partitioning.

## `sources/bpf-next/include/linux/screen_info.h`
- Purpose: helper layer around `uapi/linux/screen_info.h` for decoding boot-time firmware/video metadata into normalized kernel-friendly accessors.
- Important symbols/configuration: inline helpers compute framebuffer presence/base/size, detect VBE non-VGA mode, validate video type, and decode legacy text/video state in `screen_info_video_type()`. Exported helpers include `screen_info_resources()`, `screen_info_pixel_format()`, PCI fixups, and PCI device lookup, gated by `CONFIG_PCI`.
- Dependencies/integration/risk/study notes: depends on UAPI `struct screen_info`, `bits.h`, and optional PCI types; it integrates with early graphics/framebuffer setup and resource enumeration. Risks are architecture/firmware quirks, careful bit-width handling for 64-bit framebuffer bases, and legacy VGA heuristics in `screen_info_video_type()` that can silently fall back to `0`. Study the inline decoding helpers first; they document the normalization rules.

## `sources/bpf-next/include/linux/scs.h`
- Purpose: public Shadow Call Stack support header for task lifecycle management and runtime enablement checks.
- Important symbols/configuration: under `CONFIG_SHADOW_CALL_STACK`, it defines allocation sizing (`SCS_ORDER`, `SCS_SIZE`), allocation/free/init APIs, task accessors (`task_scs`, `task_scs_sp`), end-of-stack sentinel `SCS_END_MAGIC`, corruption check `task_scs_end_corrupted()`, and dynamic enablement through `dynamic_scs_enabled` plus `CONFIG_DYNAMIC_SCS`.
- Dependencies/integration/risk/study notes: integrates with `task_struct` / `thread_info` state and low-level task setup paths. Risks are pointer arithmetic on shadow stacks, sentinel corruption detection relying on exact layout, and semantic differences between built-in and dynamically enabled SCS. Study the `task_scs_*` accessors and the config split; the disabled stubs keep callers simple.

## `sources/bpf-next/include/linux/sctp.h`
- Purpose: core SCTP protocol structure/constant header for in-kernel networking code, mapping RFC chunk/parameter/error layouts into C structs and enums.
- Important symbols/configuration: defines `struct sctphdr`, chunk headers, many chunk-specific structs (`sctp_data_chunk`, `sctp_init_chunk`, `sctp_sack_chunk`, `sctp_addip_chunk`, `sctp_auth_chunk`, etc.), enums for chunk IDs, parameter IDs, error causes, flags, and alignment helpers `SCTP_PAD4`/`SCTP_TRUNC4`. `sctp_hdr()` extracts the common header from an `sk_buff`.
- Dependencies/integration/risk/study notes: depends on IPv4/IPv6 address structs, skbuff transport headers, and UAPI SCTP definitions; it is the binary layout backbone for parse/build logic elsewhere in the SCTP stack. Risks are exact endianness (`__be16`, `__le32`, `__u32` mix), flexible-array parsing, and RFC extension overlap across AUTH, ADD-IP, PR-SCTP, RECONF, and UDP encapsulation. Study the common header/chunk model and parameter enums first; the rest is mostly wire-format specialization.

## `sources/bpf-next/include/linux/scx200.h`
- Purpose: register/offset constant header for National Semiconductor SCx200 CPU configuration blocks.
- Important symbols/configuration: exports `scx200_cb_base`, `scx200_cb_present()`, and many fixed register offsets/sizes for watchdog, timer, clock generator, GPIO block sizing, and misc configuration (`SCx200_PMR`, `SCx200_MCR`, `SCx200_INTSEL`, etc.).
- Dependencies/integration/risk/study notes: this is hardware-description glue for SCx200 platform drivers. Risks are entirely register-level: constants must match silicon/errata, and `SCx200_CB_BASE_FIXED` hints at chipset-specific quirks. Study it as a pure register map, not as a behavioral API.

## `sources/bpf-next/include/linux/scx200_gpio.h`
- Purpose: inline GPIO access helpers for SCx200 hardware, built on a shadow register model and port I/O.
- Important symbols/configuration: exports `scx200_gpio_configure()`, globals for base/shadow/ops, presence check, and inline operations `scx200_gpio_get/current/set_high/set_low/set/change`. Macro helpers compute bank, IO address, shadow pointer, and bit index; `__SCx200_GPIO_OUT` issues `outsl`.
- Dependencies/integration/risk/study notes: integrates with low-level x86-style port I/O, bitops, and the platform globals defined elsewhere. Risks are macro side effects, implicit reliance on `inl/outsl/set_bit/clear_bit/change_bit` visibility, no locking in these inlines, and shadow-vs-hardware divergence if multiple writers exist. Study the banking math and shadow semantics first.

## `sources/bpf-next/include/linux/seccomp.h`
- Purpose: top-level seccomp interface for syscall filtering/runtime enforcement, exposing mode queries, `prctl` hooks, filter lifecycle helpers, and configuration-dependent stubs.
- Important symbols/configuration: `SECCOMP_FILTER_FLAG_MASK` centralizes accepted filter flags; `secure_computing()` checks per-thread syscall work and dispatches to `__secure_computing()` when `CONFIG_HAVE_ARCH_SECCOMP_FILTER` is set. `CONFIG_SECCOMP`, `CONFIG_SECCOMP_FILTER`, and `CONFIG_CHECKPOINT_RESTORE` gate real implementations vs `-EINVAL`/no-op fallbacks.
- Dependencies/integration/risk/study notes: depends on UAPI seccomp constants, `struct seccomp` from `seccomp_types.h`, thread-info syscall work flags, and arch-specific seccomp hooks. Risks are config-driven semantic differences and subtle ABI/version handling for notification structs (`SECCOMP_NOTIFY_ADDFD_SIZE_*`). Study the config matrix first; most callers only need `secure_computing()`, `prctl_*`, and filter ref/lifetime helpers.

## `sources/bpf-next/include/linux/seccomp_types.h`
- Purpose: minimal type header defining the per-task seccomp state container independent of the higher-level API header.
- Important symbols/configuration: under `CONFIG_SECCOMP`, `struct seccomp` contains `mode`, `filter_count`, and locklessly accessed `filter`; otherwise both `struct seccomp` and `struct seccomp_filter` collapse to empty placeholders.
- Dependencies/integration/risk/study notes: integration point is task credential/syscall-entry state; the comment explicitly documents that `filter` is only safe from current-task context without read locking. Risks are lockless access assumptions and config-dependent empty types, which affect embedding layout. Study this before `seccomp.h` if you need task-state shape.

## `sources/bpf-next/include/linux/secretmem.h`
- Purpose: small feature gate for secretmem-backed mappings and active-state queries.
- Important symbols/configuration: when `CONFIG_SECRETMEM` is enabled, it exports `secretmem_aops`, `secretmem_mapping()`, `vma_is_secretmem()`, and `secretmem_active()`. Otherwise all helpers are hard-false stubs.
- Dependencies/integration/risk/study notes: integrates with mm `address_space` and `vm_area_struct` users that need to special-case secret memory. Risk is mostly semantic: identity is by `mapping->a_ops == &secretmem_aops`, so callers depend on stable ops object identity. Study this as a classification helper, not a full API.

## `sources/bpf-next/include/linux/secure_boot.h`
- Purpose: tiny abstraction for querying platform secure-boot state.
- Important symbols/configuration: `arch_get_secureboot()` is real only with `CONFIG_HAVE_ARCH_GET_SECUREBOOT`; otherwise it is an inline `false`.
- Dependencies/integration/risk/study notes: integration is intentionally arch-owned; generic callers get a single boolean capability query. Risk is that `false` conflates “disabled” and “unsupported,” exactly as the comment states. Study only if tracing secure-boot plumbing across architecture code.

## `sources/bpf-next/include/linux/securebits.h`
- Purpose: convenience wrapper around securebits UAPI definitions.
- Important symbols/configuration: includes `uapi/linux/securebits.h` and defines `issecure(X)` as a mask check against `current_cred_xxx(securebits)`.
- Dependencies/integration/risk/study notes: integration is credential/capability logic. Risk is macro opacity: `current_cred_xxx()` comes from elsewhere, so this header assumes the caller’s include environment provides the credential accessor machinery. Study as a thin macro adapter only.

## `sources/bpf-next/include/linux/security.h`
- Purpose: central Linux Security Module API header. It declares virtually all security hook entrypoints, exported capability fallbacks, LSM metadata types, lockdown reasons, and extensive config-dependent stub implementations.
- Important symbols/configuration: key abstractions are `struct lsm_prop`, `struct lsm_context`, `enum lockdown_reason`, `enum kernel_load_data_id`, and hundreds of `security_*` hooks spanning exec, fs, inode, file, task, IPC, networking, keys, BPF, perf, io_uring, XFRM, securityfs, and notifications. `CONFIG_SECURITY`, `CONFIG_SECURITY_NETWORK`, `CONFIG_SECURITY_PATH`, `CONFIG_KEYS`, `CONFIG_AUDIT`, `CONFIG_BPF_SYSCALL`, and others decide whether calls dispatch to real LSM code or capability/no-op fallbacks.
- Dependencies/integration/risk/study notes: this header is a cross-subsystem choke point; many subsystems depend on it, and fallback behavior often preserves baseline capability checks via `cap_*` helpers instead of pure no-op. Risks are enormous API surface area, subtle stub semantics, and security-policy differences hidden behind config guards. Study in layers: first lockdown/LSM metadata, then capability fallbacks, then the hook families relevant to your subsystem.

## `sources/bpf-next/include/linux/sed-opal-key.h`
- Purpose: accessor interface for SED Opal authentication keys, allowing platform-specific keystore backends.
- Important symbols/configuration: `sed_read_key()` / `sed_write_key()` are available only with `CONFIG_PSERIES_PLPKS_SED`; otherwise both return `-EOPNOTSUPP`.
- Dependencies/integration/risk/study notes: integrates with storage encryption/key management code that wants an abstract keystore hook. Risk is lack of header guard in this snippet and reliance on callers tolerating unsupported backends cleanly. Study together with Opal device control code, not in isolation.

## `sources/bpf-next/include/linux/sed-opal.h`
- Purpose: core public kernel API for TCG Opal self-encrypting drive support.
- Important symbols/configuration: defines opaque `struct opal_dev`, transport callback type `sec_send_recv`, lifecycle APIs `init_opal_dev()` / `free_opal_dev()`, suspend-unlock helper, ioctl dispatch `sed_ioctl()`, and command classifier `is_sed_ioctl()`. `CONFIG_BLK_SED_OPAL` controls real support; otherwise helpers are inert stubs and `is_sed_ioctl()` is always false.
- Dependencies/integration/risk/study notes: depends on UAPI Opal ioctl definitions and a caller-supplied security send/receive transport. Risks are ioctl surface breadth, config-gated false negatives from `is_sed_ioctl()`, and opaque device lifetime management. Study `sec_send_recv` plus the recognized ioctl list first; that is the integration boundary.

## `sources/bpf-next/include/linux/seg6.h`
- Purpose: thin kernel wrapper that re-exports Segment Routing v6 core UAPI definitions.
- Important symbols/configuration: only includes `<uapi/linux/seg6.h>`.
- Dependencies/integration/risk/study notes: no kernel-private API is added here; any behavior is elsewhere. Study only if you need the include path used by in-kernel SRv6 code.

## `sources/bpf-next/include/linux/seg6_genl.h`
- Purpose: wrapper for SRv6 generic-netlink UAPI definitions.
- Important symbols/configuration: only includes `<uapi/linux/seg6_genl.h>`.
- Dependencies/integration/risk/study notes: integration is naming/visibility only; no private helpers or state. Risks are entirely in the UAPI schema, not this header.

## `sources/bpf-next/include/linux/seg6_hmac.h`
- Purpose: wrapper for SRv6 HMAC UAPI definitions.
- Important symbols/configuration: only includes `<uapi/linux/seg6_hmac.h>`.
- Dependencies/integration/risk/study notes: this header adds no kernel-side logic. Study the UAPI header for actual fields and constants.

## `sources/bpf-next/include/linux/seg6_iptunnel.h`
- Purpose: wrapper for SRv6 IP tunnel UAPI definitions.
- Important symbols/configuration: only includes `<uapi/linux/seg6_iptunnel.h>`.
- Dependencies/integration/risk/study notes: pure include indirection; no private ABI additions.

## `sources/bpf-next/include/linux/seg6_local.h`
- Purpose: wrapper for SRv6 local processing UAPI definitions.
- Important symbols/configuration: only includes `<uapi/linux/seg6_local.h>`.
- Dependencies/integration/risk/study notes: same pattern as the other `seg6_*` wrappers; useful mainly for include consistency.

## `sources/bpf-next/include/linux/selection.h`
- Purpose: console selection/cut-paste interface between VT, console, tty, and selection code.
- Important symbols/configuration: exports selection control (`clear_selection`, `set_selection_user/kernel`, `paste_selection`, `sel_loadlut`), mouse reporting hooks, glyph/screen access helpers, console cursor XY helpers, and unicode screen copy helpers. Also exposes global console palette tables and `console_blanked`.
- Dependencies/integration/risk/study notes: integrates tightly with `tty_struct`, `vc_data`, VT buffer code, and console screen memory helpers. Risks are legacy console coupling, global mutable palette state, and mixed user/kernel entrypoints around selection structures. Study the user/kernel selection setters and `vc_*` screen helpers first.

## `sources/bpf-next/include/linux/sem.h`
- Purpose: SysV semaphore process-lifecycle helper API.
- Important symbols/configuration: under `CONFIG_SYSVIPC`, exports `copy_semundo()` and `exit_sem()`; otherwise they are no-op success stubs.
- Dependencies/integration/risk/study notes: integrates with task fork/exit paths and `sem_types.h` state. Risk is config-dependent behavior: callers must tolerate SysV IPC being compiled out. Study only if tracing semaphore undo handling.

## `sources/bpf-next/include/linux/sem_types.h`
- Purpose: tiny type definition for per-task SysV semaphore bookkeeping.
- Important symbols/configuration: `struct sysv_sem` contains `undo_list` only when `CONFIG_SYSVIPC` is enabled.
- Dependencies/integration/risk/study notes: meant for embedding into broader task or IPC state without dragging in full semaphore internals. Risk is layout/config variability. Study as a storage shim.

## `sources/bpf-next/include/linux/semaphore.h`
- Purpose: kernel counting/binary semaphore API and type definition.
- Important symbols/configuration: defines `struct semaphore`, static/dynamic initializers (`__SEMAPHORE_INITIALIZER`, `DEFINE_SEMAPHORE`, `sema_init()`), down/up APIs, and optional hung-task tracking via `CONFIG_DETECT_HUNG_TASK_BLOCKER`. Notably, this implementation uses `first_waiter` instead of a full waiter list in the public struct.
- Dependencies/integration/risk/study notes: depends on spinlocks and internal waiter management in `kernel/locking/semaphore.c`. Risks are misuse versus mutexes, especially ownership differences called out in comments, and reliance on opaque internals not being accessed directly. Study `down*()` semantics and the initializer macros first.

## `sources/bpf-next/include/linux/seq_buf.h`
- Purpose: bounded string/binary formatting helper for incremental writes into caller-owned buffers, commonly used in tracing/debug code.
- Important symbols/configuration: `struct seq_buf` tracks buffer, size, and current len; inline helpers manage clear/init/overflow/state queries, raw buffer acquisition via `seq_buf_get_buf()`, commit/pop/string finalization, and many formatted output externs (`seq_buf_printf`, `seq_buf_putmem_hex`, `seq_buf_hex_dump`, etc.). Overflow is represented by `len > size`.
- Dependencies/integration/risk/study notes: depends on `seq_file` for bridging output, plus `BUG/WARN` and min/max helpers. Risks are explicit overflow state encoding, caller responsibility around `seq_buf_get_buf()`/`seq_buf_commit()`, and `seq_buf_str()` mutating the last byte for termination. Study the overflow contract first; it differs from simple truncating string builders.

## `sources/bpf-next/include/linux/seq_file.h`
- Purpose: core sequential-file API for procfs/debugfs/sysfs-style virtual file iteration and formatted output.
- Important symbols/configuration: `struct seq_file` stores buffer state and iterator metadata; `struct seq_operations` defines `start/stop/next/show`. Key helpers include buffer access/commit, formatted printers, path escaping, single-open helpers, private-allocation helpers, list/hlist iteration helpers, and convenience macros like `DEFINE_SHOW_ATTRIBUTE` and `DEFINE_PROC_SHOW_ATTRIBUTE`.
- Dependencies/integration/risk/study notes: integrates with VFS `struct file`, procfs/proc_ops, user namespaces, and many virtual-file producers across the kernel. Risks are overflow/restart semantics (`m->count == m->size` means retry with larger buffer), iterator correctness, and macro-generated file operations hiding ownership assumptions (`THIS_MODULE`, `inode->i_private`, `pde_data`). Study `seq_operations`, `seq_open/read/lseek/release`, and single-open patterns first.

## `sources/bpf-next/include/linux/seq_file_net.h`
- Purpose: small seq_file extension for netns-aware proc/debug iterators.
- Important symbols/configuration: `struct seq_net_private` optionally stores `struct net *` plus tracking state under `CONFIG_NET_NS`; helpers `seq_file_net()` and `seq_file_single_net()` return the relevant namespace or `init_net`.
- Dependencies/integration/risk/study notes: integrates with network namespace lifetime tracking and seq_file private data conventions. Risk is private-data shape: `seq_file_net()` assumes `private` points to `seq_net_private`, while `seq_file_single_net()` assumes `private` is directly a `struct net *`. Study which helper matches the opener you are using.

## `sources/bpf-next/include/linux/seqlock.h`
- Purpose: implementation API for sequence counters and seqlocks, covering lockless readers, serialized writers, associated-lock seqcounts, latch seqcounts, and scoped helper patterns.
- Important symbols/configuration: defines init macros and helpers for `seqcount_t` and `seqcount_LOCKNAME_t`, reader APIs (`read_seqcount_begin/retry`, raw variants), writer APIs (`write_seqcount_begin/end`, barrier/invalidate), latch APIs (`seqcount_latch_t`), full `seqlock_t` reader/writer APIs, and scoped retry helpers like `scoped_seqlock_read()`. Behavior is sensitive to `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_PREEMPT_RT`, and KCSAN instrumentation.
- Dependencies/integration/risk/study notes: integrates with lockdep, preemption control, spinlocks/mutexes/rwlocks, and memory-ordering primitives. Risks are high: correctness depends on exact writer serialization, non-pointer-data rule for seqcount readers, PREEMPT_RT special handling, and barrier discipline. Study in this order: plain `seqcount_t`, associated-lock seqcounts, `seqlock_t`, then latch/scoped helpers.

## `sources/bpf-next/include/linux/seqlock_api.h`
- Purpose: compatibility/umbrella header that simply includes `seqlock.h`.
- Important symbols/configuration: no symbols beyond the transitive include.
- Dependencies/integration/risk/study notes: useful as an API alias only; all real content lives in `seqlock.h`.

## `sources/bpf-next/include/linux/seqlock_types.h`
- Purpose: type-only companion for sequence counters and seqlocks, separated from the operational API.
- Important symbols/configuration: defines `seqcount_t`, `seqcount_{raw_spinlock,spinlock,rwlock,mutex}_t`, `__SEQ_LOCK`, and `seqlock_t` via `context_lock_struct(seqlock)`. Comments document core constraints: writers must be serialized/non-preemptible, and plain seqcounts are unsafe for pointer-bearing protected data.
- Dependencies/integration/risk/study notes: integrates with lockdep, mutex, and spinlock type headers. Risk is conceptual misuse: the comments are part of the contract, especially the pointer-safety limitation and PREEMPT_RT accommodation. Study this before `seqlock.h` if you want the raw data model first.

## `sources/bpf-next/include/linux/serdev.h`
- Purpose: serial-device bus core public API, modeling UART-like controllers and attached client devices as a bus separate from TTY userspace.
- Important symbols/configuration: key objects are `struct serdev_device`, `struct serdev_controller`, their respective ops tables, open/close/read-write/modem-control helpers, registration APIs, and driver registration macros. `CONFIG_SERIAL_DEV_BUS`, `CONFIG_SERIAL_DEV_CTRL_TTYPORT`, `CONFIG_ACPI`, and `CONFIG_OF` gate major features and fallbacks.
- Dependencies/integration/risk/study notes: integrates with device model, termios, completions, mutexes, TTY-port bridging, ACPI UART resources, and OF lookup. Risks are async callback context rules (`receive_buf` may sleep, `write_wakeup` must not), config-dependent no-op/stub behavior, and lifetime coupling between controller and attached serdev. Study the device/controller split and the callback contracts first.

## `sources/bpf-next/include/linux/serial.h`
- Purpose: generic serial/UART helper header supplementing serial UAPI/register definitions.
- Important symbols/configuration: defines interrupt masks like `UART_IER_ALL_INTR`, line-status helper `uart_lsr_tx_empty()`, modem-status mask `UART_MSR_STATUS_BITS`, and `struct async_icount` for line/event counters.
- Dependencies/integration/risk/study notes: integration is broad across serial drivers that use standard UART register definitions from UAPI. Risk is low; this is mostly shared constants plus a tiny helper. Study it as common glue above raw register headers.

## `sources/bpf-next/include/linux/serial_8250.h`
- Purpose: central kernel-facing API for 8250/16550-class UART drivers and the shared 8250 core.
- Important symbols/configuration: defines platform data `plat_serial8250_port`, core ops `uart_8250_ops`, RS485 timer state `uart_8250_em485`, and the main runtime port struct `uart_8250_port` with cached registers, DMA hooks, divisor-latch callbacks, GPIO modem control, and overrun backoff state. Exports registration, startup/shutdown, IRQ handling, console setup/write, earlycon setup, and chipset-specific helpers gated by console/RT288X config.
- Dependencies/integration/risk/study notes: integrates with `serial_core`, `platform_device`, timers/hrtimers, delayed work, DMA, early console, and console suspend logic. Risks are high hardware variance, cached register coherency (`lsr_saved_flags`, `msr_saved_flags`), lock expectations on callbacks like `dl_write`, and many optional extension hooks. Study `uart_8250_port` first; it captures most of the core’s expectations.

## `sources/bpf-next/include/linux/serial_bcm63xx.h`
- Purpose: register map and bit definitions for Broadcom BCM63xx UART hardware.
- Important symbols/configuration: defines offsets for control/baud/misc/ext-input/interrupt/FIFO registers and detailed masks/shifts for stop bits, parity, FIFO thresholds/fill levels, modem inputs, interrupt status/masks, and FIFO error reporting.
- Dependencies/integration/risk/study notes: this is a pure MMIO register-description header for the BCM63xx serial driver. Risks are bitfield correctness and one apparent oddity: `UART_CTL_TXPAREVEN_SHIFT` and `UART_CTL_TXPAREN_SHIFT` both use shift `18`, which may be intentional hardware encoding or a detail worth verifying in the implementation/spec. Study it as a datasheet transcription.
