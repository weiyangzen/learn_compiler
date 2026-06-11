## `sources/bpf-next/drivers/misc/sgi-gru/grukservices.c`
- Purpose: kernel-side GRU service layer for reserving/loading kernel GRU contexts, exposing async GRU resource reservation, message-queue send/receive helpers, GPA read/copy helpers, and internal startup quicktests.
- Important symbols/config: `gru_load_kernel_context()`, `gru_lock_kernel_context()`, `gru_get_cpu_resources()`, async handle macros `ASYNC_*`, retry policy `EXCEPTION_RETRY_LIMIT`, message queue status constants `MQS_*`, per-CPU kernel reservation sizes `GRU_NUM_KERNEL_CBR` and `GRU_NUM_KERNEL_DSR_BYTES`.
- Dependencies: relies heavily on GRU core state from `grutables.h` and low-level instruction/handle helpers from `gru.h`, `gru_instructions.h`, and `grulib.h`; NUMA/blade topology comes from UV (`uv_hub.h`).
- Integration role: this is the service surface used by other kernel code, including SGI XP/UV code, to perform GRU-backed cross-partition messaging and physical-address memory operations without directly managing GRU context lifecycle.
- Risks: kernel-context load/unload can sleep and steals user contexts under pressure; `gru_free_kernel_contexts()` deliberately skips busy contexts; message-queue recovery paths are subtle and depend on GRU substatus correctness; `gru_abort()` panics on fatal errors; quicktests mutate real GRU resources and are debug-oriented.
- Study notes: the message queue implementation is split-ring style with half-queue flipping via AMO/CAS on `gru_mesq_head`; async reservations are currently one-per-blade; exception handling retries only selected causes and reissues by setting `icmd = 1`.

## `sources/bpf-next/drivers/misc/sgi-gru/grukservices.h`
- Purpose: public kernel header for GRU kernel services, especially message queues, GPA read/copy, and async resource reservation APIs.
- Important symbols/config: `struct gru_message_queue_desc`, `gru_create_message_queue()`, `gru_send_message_gpa()`, `gru_get_next_message()`, `gru_free_message()`, `gru_read_gpa()`, `gru_copy_gpa()`, async reservation/lock/wait functions, and message send status codes `MQE_*`.
- Dependencies: assumes `struct completion` and GRU constants/types are available through including code paths; API is intentionally thin and opaque about internal queue layout.
- Integration role: shared contract between GRU implementation and clients such as UV/XP code using GRU-backed transport or remote-memory reads/copies.
- Risks: ABI is C-struct based, so field layout of `gru_message_queue_desc` matters to in-tree callers; comments note missing policy knobs and interrupt-vector plumbing limitations.
- Study notes: message payloads reserve the first 32 bits for GRU transport metadata, so callers must not treat the first word as application-owned.

## `sources/bpf-next/drivers/misc/sgi-gru/grulib.h`
- Purpose: user/kernel shared GRU control definitions, mainly ioctl numbers and request/response structures for context management, exception detail, dumps, statistics, and test hooks.
- Important symbols/config: device naming macros `GRU_BASENAME`/`GRU_FULLNAME`, ioctl namespace `GRU_IOCTL_NUM`, ioctl commands like `GRU_CREATE_CONTEXT`, `GRU_SET_CONTEXT_OPTION`, `GRU_USER_CALL_OS`, `GRU_KTEST`, and request structs such as `gru_create_context_req`, `gru_set_context_option_req`, `gru_dump_chiplet_state_req`, `gru_config_info`.
- Dependencies: depends on GRU architectural types from `gru.h` like `struct gru_gseg_statistics`; intended for both driver internals and userspace-facing ioctl marshalling.
- Integration role: defines the stable control-plane boundary for `/dev/gru`.
- Risks: ioctl numbers and struct layouts are ABI-sensitive; comments mark some interfaces as temporary/testing-oriented, so semantics may be historical rather than polished.
- Study notes: the file mixes production ioctls with explicit test/emulator helpers, which is useful when separating true ABI from debug-only control paths.

## `sources/bpf-next/drivers/misc/sgi-gru/grumain.c`
- Purpose: core GRU context manager for ASID allocation, per-thread/per-VMA GRU state allocation, chiplet resource reservation, context load/unload/save/restore, and GRU page-fault handling.
- Important symbols/config: `gru_cpu_fault_map_id()`, ASID flow `gru_wrap_asid()`/`gru_reset_asid_limit()`/`gru_assign_asid()`, resource reservation helpers, `gru_alloc_gts()`, `gru_alloc_thread_state()`, `gru_assign_gru_context()`, `gru_load_context()`, `gru_unload_context()`, `gru_fault()`.
- Dependencies: central consumer of state/macros from `grutables.h`; depends on GRU handle ops from `gruhandles.h`, UV topology helpers, MMU notifier registration, and VMA remapping primitives.
- Integration role: this is the driver’s main runtime allocator and scheduler for GRU contexts, bridging process VM usage to physical GRU chiplets and their hardware CCH/CBR/DSR resources.
- Risks: multi-lock logic is nontrivial (`gs_lock`, `gs_asid_lock`, per-GTS mutex, blade locks, kernel-context semaphore); context stealing intentionally races using trylocks; save/restore correctness depends on CBE flush ordering; fault path may sleep/retry and can repeatedly steal contexts under pressure.
- Study notes: kernel contexts are treated specially throughout (`is_kernel_context()`), especially for interrupts and unload semantics; ASID management uses generation numbers plus lazy invalidation to avoid scanning all dormant contexts.

## `sources/bpf-next/drivers/misc/sgi-gru/gruprocfs.c`
- Purpose: `/proc/sgi_uv/gru` observability and debug knobs for statistics, MCS op timing, debug options, and live GRU/CCH status.
- Important symbols/config: `statistics_show()`, `mcs_statistics_show()`, `options_show()/write()`, sequence iterators for `cch_status` and `gru_status`, `gru_proc_init()/exit()`.
- Dependencies: consumes global counters `gru_stats`, `mcs_op_statistics`, `gru_options`, `gru_max_gids`, and live `gru_state`/`gru_thread_state` structures from `grutables.h`.
- Integration role: primary runtime inspection path for driver behavior and resource occupancy.
- Risks: statistics reset is blunt `memset()` on atomic-containing structs; status output reads live state without extra locking, so it is best-effort diagnostic output rather than strongly consistent state.
- Study notes: `debug_options` is a bitmask front-end for `OPT_DPRINT` and `OPT_STATS`, so proc writes directly alter logging/statistics overhead.

## `sources/bpf-next/drivers/misc/sgi-gru/grutables.h`
- Purpose: central internal header defining GRU driver global state, per-mm/per-vma/per-thread/per-chiplet/per-blade tables, stats, macros, lock helpers, and cross-file function prototypes.
- Important symbols/config: `struct gru_stats_s`, `struct gru_mm_struct`, `struct gru_vma_data`, `struct gru_thread_state`, `struct gru_state`, `struct gru_blade_state`, stats/debug macros `STAT()` and `gru_dbg()`, ASID macros `GRUASID`, iteration macros like `for_each_gru_on_blade`, handle lock helpers, and `is_kernel_context()`.
- Dependencies: includes kernel MMU/wait/mutex/refcount types plus GRU architectural headers `gru.h`, `grulib.h`, `gruhandles.h`.
- Integration role: shared internal contract across the GRU driver; nearly every GRU source file depends on these structures and macros.
- Risks: structure layout is large and performance-sensitive; comments indicate some fields are protected by different locks, so misuse can silently corrupt shared state; `gru_thread_state.ts_gdata[]` is a flexible tail buffer whose sizing must stay aligned with `gru_alloc_gts()`.
- Study notes: this header is the best map of driver architecture and locking domains; the comments around table relationships explain the intended object graph better than the code paths do.

## `sources/bpf-next/drivers/misc/sgi-gru/grutlbpurge.c`
- Purpose: GRU-side TLB invalidation and MMU notifier integration for keeping GRU translations coherent with Linux MM changes.
- Important symbols/config: TGH selection helpers `get_off_blade_tgh()`/`get_on_blade_tgh()`, `gru_flush_tlb_range()`, `gru_flush_all_tlb()`, MMU notifier callbacks `gru_invalidate_range_start/end`, notifier lifecycle `gru_register_mmu_notifier()`/`gru_drop_mmu_notifier()`, and `gru_tgh_flush_init()`.
- Dependencies: uses `gru_mm_struct.ms_asidmap/ms_asids`, TGH handle accessors from `grutables.h`, UV blade locality helpers, and kernel MMU notifier API.
- Integration role: connects Linux VM invalidation events to GRU hardware invalidates or lazy ASID recycling; also sets per-chiplet TGH allocation policy for local vs remote flushes.
- Risks: invalidate path scans every GRU in the address-space bitmap while holding `ms_asid_lock`; huge pages are explicitly not handled beyond a TODO; local/remote TGH selection assumes current UV topology and finite TGH handle count.
- Study notes: the optimization split is important: active contexts get direct TGH invalidates, inactive ones just have their ASID zeroed so the next load gets a fresh ASID.

## `sources/bpf-next/drivers/misc/sgi-xp/Makefile`
- Purpose: build manifest for SGI XP/XPC drivers.
- Important symbols/config: `obj-$(CONFIG_SGI_XP)` builds `xp.o`, `xpc.o`, and `xpnet.o`; `xp-y` uses `xp_main.o xp_uv.o`; `xpc-y` uses `xpc_main.o xpc_channel.o xpc_partition.o xpc_uv.o`.
- Dependencies: gated entirely by `CONFIG_SGI_XP`.
- Integration role: shows XP as a base layer and XPC as a higher-level communication module, with UV-specific implementations compiled into each.
- Risks: `xpnet.o` is declared but not shown in this subset, so the visible code is not the full SGI XP feature set.
- Study notes: useful for understanding which files are linked together and which architecture split points exist.

## `sources/bpf-next/drivers/misc/sgi-xp/xp.h`
- Purpose: public XP/XPC interface header defining return codes, registration structures, lightweight wrapper APIs, and architecture callback hooks shared by XP and its kernel users.
- Important symbols/config: partition limits `XP_MAX_NPARTITIONS_*`, channel constants `XPC_MEM_CHANNEL`/`XPC_NET_CHANNEL`, message sizing `XPC_MSG_SIZE()`, error enum `enum xp_retval`, callback types `xpc_channel_func`/`xpc_notify_func`, `struct xpc_registration`, `struct xpc_interface`, inline wrappers `xpc_send()`, `xpc_send_notify()`, `xpc_received()`, `xpc_partid_to_nasids()`.
- Dependencies: optionally includes UV headers; depends on global interface pointers exported by `xp_main.c`.
- Integration role: the API contract that decouples XPC users from the XPC implementation module.
- Risks: enum values are effectively ABI for callers and logs; wrapper behavior depends on interface pointers being non-NULL, returning `xpNotLoaded` otherwise; message size alignment differs on UV vs non-UV.
- Study notes: `xpc_registrations` and `xpc_interface` are the two core indirection points: one tracks user registrations, the other tracks whether XPC is actually loaded.

## `sources/bpf-next/drivers/misc/sgi-xp/xp_main.c`
- Purpose: XP base module that owns exported globals/function pointers and mediates channel registration between kernel clients and the XPC implementation.
- Important symbols/config: exported globals `xp_max_npartitions`, `xp_partition_id`, `xp_region_size`, `xp_pa`, `xp_socket_pa`, `xp_remote_memcpy`, `xp_cpu_to_nasid`, memory-protect hooks, `xpc_registrations[]`, `xpc_interface`, and registration functions `xpc_connect()`/`xpc_disconnect()`.
- Dependencies: uses UV init/exit glue from `xp_uv.c`; depends on `is_uv_system()` and mutex-protected registration entries from `xp.h`.
- Integration role: loadable base layer that remains stable even if XPC is absent; callers talk to XP symbols, not directly to XPC internals.
- Risks: registration/unregistration is concurrent with XPC load/unload through interface pointers; validation is mostly `DBUG_ON`, so some argument checking is debug-only.
- Study notes: `xpc_connect()` snapshots requested queue sizing and thread limits into `xpc_registrations`; once set, XPC later consumes those values when establishing per-partition channels.

## `sources/bpf-next/drivers/misc/sgi-xp/xp_uv.c`
- Purpose: UV-specific XP backend providing GPA translation, remote memcpy/MMR read via GRU services, NASID translation, and BIOS-backed memory-protection changes.
- Important symbols/config: `xp_pa_uv()`, `xp_socket_pa_uv()`, `xp_remote_mmr_read()`, `xp_remote_memcpy_uv()`, `xp_cpu_to_nasid_uv()`, `xp_expand_memprotect_uv()`, `xp_restrict_memprotect_uv()`, `xp_init_uv()`.
- Dependencies: directly depends on GRU kernel services from `../sgi-gru/grukservices.h`, UV GPA helpers, and on x86-64 BIOS memprotect routines.
- Integration role: binds the generic XP interface to GRU-based remote memory operations on UV systems.
- Risks: remote MMR reads only support 8-byte transfers; GRU failures are collapsed to `xpGruCopyError`; code is UV/x86-specific and hard-errors unsupported builds.
- Study notes: this file is the clearest coupling point between XP/XPC and the GRU subsystem: normal remote copies use `gru_copy_gpa()`, MMR space reads use `gru_read_gpa()`.

## `sources/bpf-next/drivers/misc/sgi-xp/xpc.h`
- Purpose: internal XPC architecture and protocol header describing reserved-page format, UV message formats, per-channel/per-partition state machines, control flags, and XPC arch-ops interface.
- Important symbols/config: version helpers `XPC_VERSION_*`, heartbeat timing defaults, reserved page `struct xpc_rsvd_page`, GRU MQ structs `xpc_gru_mq_uv`, activate/notify message headers, `struct xpc_channel`, `struct xpc_partition`, flag sets `XPC_C_*`, channel-control flags `XPC_CHCTL_*`, act-state enums `XPC_P_AS_*`, setup-state enums `XPC_P_SS_*`, `struct xpc_arch_operations`.
- Dependencies: builds on `xp.h`; references many cross-file globals/functions from XPC core and UV-specific implementation.
- Integration role: canonical map of XPC protocol/state machine and the architecture plug-in boundary.
- Risks: many state flags are tightly coupled to handshake sequencing; reserved-page layout is effectively inter-partition ABI; several fields are dual-use/overloaded between GRU transport and XPC internal queues.
- Study notes: if studying behavior, start with `struct xpc_channel.flags` and `struct xpc_arch_operations`; most runtime logic in `xpc_channel.c` and `xpc_main.c` is just state-machine driving over those definitions.

## `sources/bpf-next/drivers/misc/sgi-xp/xpc_channel.c`
- Purpose: channel-level XPC state machine for open/close handshakes, send/receive operations, disconnect teardown, and worker-kthread orchestration triggers.
- Important symbols/config: `xpc_process_connect()`, `xpc_process_disconnect()`, `xpc_process_openclose_chctl_flags()`, `xpc_connect_channel()`, `xpc_process_sent_chctl_flags()`, `xpc_disconnect_channel()`, `xpc_allocate_msg_wait()`, send entrypoints `xpc_initiate_send()`/`xpc_initiate_send_notify()`, delivery path `xpc_deliver_payload()` and `xpc_initiate_received()`.
- Dependencies: depends on `xpc_arch_ops` for all architecture-specific control-message transport and payload queue manipulation; uses `xpc_registrations`, partition/channel structures, and many flag macros from `xpc.h`.
- Integration role: generic protocol engine shared across architectures; actual wire/memory movement is delegated to arch ops.
- Risks: lock discipline is subtle and explicitly spans blocking arch callbacks by temporarily dropping channel locks; disconnect logic must coordinate flags, callouts, kthreads, and references; delayed chctl replay is easy to misunderstand.
- Study notes: the open handshake is symmetric and progresses through `OPENREQUEST -> OPENREPLY -> OPENCOMPLETE`; disconnect teardown is reference-count driven and only finalizes once both kthreads and queue references drain.

## `sources/bpf-next/drivers/misc/sgi-xp/xpc_main.c`
- Purpose: top-level XPC module lifecycle, heartbeat checker, discovery startup, partition/channel infrastructure setup/teardown, kthread management, sysctl/module parameters, and shutdown/reboot handling.
- Important symbols/config: sysctl-backed timers `xpc_hb_interval`, `xpc_hb_check_interval`, `xpc_disengage_timelimit`; threads `xpc_hb_checker()` and `xpc_initiate_discovery()`; channel manager `xpc_channel_mgr()`, kthread helpers `xpc_activate_kthreads()`/`xpc_create_kthreads()`, partition setup `xpc_setup_partitions()`, exit path `xpc_do_exit()`, die/reboot notifiers.
- Dependencies: requires `xpc_arch_ops` to provide architecture-specific activation, heartbeat, chctl, and payload behavior; uses global XP interface setup via `xpc_set_interface()`.
- Integration role: orchestrator for the whole XPC subsystem, exporting the API once initialization succeeds and withdrawing it during teardown.
- Risks: shutdown path is complex and must serialize discovery thread, heartbeat thread, disengage timers, and remote deactivation; kthread creation failure can force channel disconnects; multiple timers/threads interact through shared state and waits.
- Study notes: this file contains policy, not transport details; the per-partition channel manager loop is the core runtime scheduler once a partition is active.

## `sources/bpf-next/drivers/misc/sgi-xp/xpc_partition.c`
- Purpose: partition discovery and lifecycle support, including reserved-page setup/discovery, remote reserved-page reads, activation/deactivation state transitions, disengage timeout handling, and nasid-mask queries.
- Important symbols/config: globals `xpc_exiting`, `xpc_rsvd_page`, `xpc_mach_nasids`, `xpc_partitions`; aligned alloc helper `xpc_kmalloc_cacheline_aligned()`, reserved-page access `xpc_get_rsvd_page_pa()`, `xpc_setup_rsvd_page()`, `xpc_get_remote_rp()`, `xpc_discovery()`, `xpc_deactivate_partition()`, `xpc_partition_disengaged()`, `xpc_initiate_partid_to_nasids()`.
- Dependencies: depends on XP hooks `xp_remote_memcpy`, `xp_pa`, `xp_socket_pa`, `xp_cpu_to_nasid`, plus `xpc_arch_ops` for activation/deactivation requests and partition-engagement tracking.
- Integration role: supplies the partition-level control plane that feeds `xpc_main.c` activation and `xpc_channel.c` channel setup.
- Risks: reserved-page probing is remote-memory dependent and retries via SAL-like callbacks; discovery logic assumes machine/partition nasid masks are trustworthy; disengage timeout can forcefully assume remote disengagement after deadline.
- Study notes: `ts_jiffies` in the reserved page is the “initialized/alive” marker; discovery walks regions/nasids rather than a direct partition table, which reflects the underlying hardware model.
