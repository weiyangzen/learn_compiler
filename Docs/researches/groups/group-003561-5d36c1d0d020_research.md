## `sources/bpf-next/fs/dlm/lowcomms.c`
- Purpose: lowest DLM transport layer. Owns socket lifecycle, listen/accept/connect, async send/receive workqueues, per-node buffering, and handoff to `midcomms` via `dlm_validate_incoming_buffer()` and `dlm_process_incoming_buffer()`.
- Important symbols: `struct connection`, `struct writequeue_entry`, `struct dlm_msg`, `struct dlm_proto_ops`; flags `CF_*`; workqueues `io_workqueue`/`process_workqueue`; TCP/SCTP ops tables `dlm_tcp_ops`/`dlm_sctp_ops`.
- Dependencies: kernel socket APIs, SCTP/TCP helpers, `dlm_config` (`ci_protocol`, `ci_tcp_port`, `ci_buffer_size`, `ci_mark`), memory allocators from `memory.c`, resend hook `dlm_midcomms_unack_msg_resend()`.
- Integration role: `dlm_lowcomms_new_msg()` allocates send buffers for upper layers; `receive_from_sock()` validates framing then queues buffers into `processqueue`; startup/shutdown are called by `midcomms`.
- Risks: complex lifetime/locking around `sock_lock`, `writequeue_lock`, SRCU, and `othercon` crossover sockets; partial-send handling intentionally drops dirty head entries on disconnect; receive-side backpressure relies on `processqueue_count` thresholds and can stall on bursts.
- Study notes: transport selection is cluster-wide; SCTP uses multi-address rotation and full-duplex shutdown, TCP uses only the first local address and half-close semantics.

## `sources/bpf-next/fs/dlm/lowcomms.h`
- Purpose: public interface for low-level DLM communications plus size/hash helpers.
- Important symbols: `DLM_MIDCOMMS_OPT_LEN`, `DLM_MAX_APP_BUFSIZE`, `CONN_HASH_SIZE`, inline `nodeid_hash()`.
- Dependencies: includes `dlm_internal.h` for wire struct sizes like `struct dlm_opts`.
- Integration role: consumed by `midcomms`, `memory`, `member`, `rcom`, and recovery paths for connection management and raw message allocation.
- Risks: declares `dlm_lowcomms_shutdown_node()` and `dlm_midcomms_receive_done()` but no implementation is visible in this subset; worth checking cross-file consistency in the full tree.
- Study notes: `DLM_MAX_APP_BUFSIZE` is the application payload budget after midcomms option headers.

## `sources/bpf-next/fs/dlm/lvb_table.h`
- Purpose: exposes a precomputed lock-value-block operation matrix.
- Important symbols: `extern const int dlm_lvb_operations[8][8];`
- Dependencies: none in-file; consumers likely index by lock mode transitions.
- Integration role: imported by user/kernel lock handling to decide LVB semantics.
- Risks: table contents are not visible here, so behavior cannot be validated from this subset alone.
- Study notes: because the symbol is extern and fixed-size, callers implicitly depend on stable lock-mode numbering.

## `sources/bpf-next/fs/dlm/main.c`
- Purpose: module entry/exit for the DLM subsystem.
- Important symbols: global workqueue `dlm_wq`; `init_dlm()` / `exit_dlm()`; exported symbols `dlm_new_lockspace`, `dlm_release_lockspace`, `dlm_lock`, `dlm_unlock`.
- Dependencies: initialization order spans `memory`, `midcomms`, `lockspace`, `config`, debugfs, userspace device support, and plock support.
- Integration role: bootstraps allocator caches before comms/lockspace logic, and tears them down in reverse order.
- Risks: failure unwinding is manual and order-sensitive; `dlm_wq` must exist for later deferred work elsewhere in the subsystem.
- Study notes: tracepoints are instantiated here via `CREATE_TRACE_POINTS`.

## `sources/bpf-next/fs/dlm/member.c`
- Purpose: manages lockspace membership, node slot assignment/generation tracking, and stop/start transitions around recovery.
- Important symbols: slot helpers `dlm_slots_version()`, `dlm_slot_save()`, `dlm_slots_copy_in/out()`, `dlm_slots_assign()`; membership helpers `dlm_recover_members()`, `dlm_ls_stop()`, `dlm_ls_start()`.
- Dependencies: `lowcomms` for eager connection bring-up, `midcomms` for member add/remove, `recoverd` coordination, `rcom` status pings, config node lists from `dlm_config_nodes()`.
- Integration role: bridges cluster membership changes into both communications layers and recovery state, building ordered member lists and weighted node arrays used elsewhere.
- Risks: slot generation/assignment logic is strict and aborts on mismatches; membership updates must report all changes before aborting recovery; several paths assume consistent `comm_seq` and config snapshots.
- Study notes: low-nodeid optimization is central: one node aggregates slot information, others poll it; `ls_recv_active` and requestqueue blocking in `dlm_ls_stop()` are key to recovery race avoidance.

## `sources/bpf-next/fs/dlm/member.h`
- Purpose: declarations for membership and slot-management APIs.
- Important symbols: `dlm_ls_stop/start()`, `dlm_recover_members()`, slot copy/assign helpers, `dlm_lsop_recover_done()`.
- Dependencies: opaque reliance on `struct dlm_ls`, `struct dlm_recover`, `struct dlm_member`, `struct dlm_rcom`, `struct dlm_slot`.
- Integration role: used by recovery, lockspace management, and rcom handling.
- Risks: header is straightforward; any mismatch between slot API callers and on-wire `rcom_config` layout will surface at runtime, not compile time.
- Study notes: function naming cleanly splits control-plane membership from slot serialization.

## `sources/bpf-next/fs/dlm/memory.c`
- Purpose: central slab-cache creation/destruction and typed alloc/free wrappers for DLM core objects.
- Important symbols: caches `writequeue_cache`, `mhandle_cache`, `msg_cache`, `lkb_cache`, `rsb_cache`, `cb_cache`; `dlm_memory_init()` / `dlm_memory_exit()`.
- Dependencies: cache constructors from `lowcomms` and `midcomms`; AST callback objects from `ast.h`; RCU-delayed frees for `dlm_rsb` and `dlm_lkb`.
- Integration role: gives the subsystem uniform allocation sites and encapsulates special teardown rules such as freeing LVBs and user args under RCU callbacks.
- Risks: many allocators use `GFP_ATOMIC`, so sustained memory pressure can fail message/lock allocation; `dlm_memory_exit()` depends on `rcu_barrier()` before cache destruction.
- Study notes: `dlm_free_lkb()` handles embedded userspace state for user-owned locks, which is ABI-relevant for `user.c`.

## `sources/bpf-next/fs/dlm/memory.h`
- Purpose: public allocator/free declarations for DLM object types.
- Important symbols: wrappers for `dlm_rsb`, `dlm_lkb`, LVBs, `dlm_mhandle`, `writequeue_entry`, `dlm_msg`, `dlm_callback`.
- Dependencies: opaque types from the rest of DLM.
- Integration role: keeps callers away from raw cache names and allows implementation-specific freeing rules.
- Risks: none in-file; correctness depends on pairing alloc/free APIs with the right object lifetime domain.
- Study notes: presence of message/writequeue allocators shows that comms buffering is intentionally routed through the shared memory layer.

## `sources/bpf-next/fs/dlm/midcomms.c`
- Purpose: reliable messaging layer above `lowcomms`, adding sequencing, ACK/retransmit, version detection, and DLM-level FIN shutdown semantics.
- Important symbols: `struct midcomms_node`, `struct dlm_mhandle`; node flags `DLM_NODE_FLAG_*`; state machine `DLM_CLOSED`..`DLM_CLOSING`; receive paths `dlm_midcomms_receive_buffer_3_1/3_2()`.
- Dependencies: `lowcomms` for transport send/resend/close/startup, `memory` for mhandle cache, `dlm_receive_buffer()` in higher layers, tracepoints, debugfs helpers, config constants.
- Integration role: wraps 3.2 messages in `struct dlm_opts` with sequence numbers, keeps unacked sends in `send_queue`, and replays them after lowcomms reconnect/error callbacks.
- Risks: concurrency is nontrivial across SRCU, RCU, send queue spinlocks, and shutdown waitqueues; version detection depends on early RCOM traffic; 3.1 nodes bypass reliability features and shutdown state handling.
- Study notes: ACK batching thresholds (`DLM_SEND_ACK_BACK_MSG_THRESHOLD`, `DLM_RECV_ACK_BACK_MSG_THRESHOLD`) reduce chatter; `midcomms_close()` is the hard-fence path that drops queued messages after removing the node.

## `sources/bpf-next/fs/dlm/midcomms.h`
- Purpose: public API for reliable DLM communications and mid-layer node introspection.
- Important symbols: message validation/processing entry points, `dlm_midcomms_get_mhandle()` / `dlm_midcomms_commit_mhandle()`, lifecycle controls, resend/close helpers, debug/introspection getters.
- Dependencies: opaque `struct midcomms_node`, `struct dlm_mhandle`.
- Integration role: consumed by recovery, rcom, lock/message senders, and startup/shutdown code.
- Risks: commit/get APIs require strict pairing because SRCU unlock is deferred into commit.
- Study notes: `rawmsg_send()` is explicitly debug-oriented and bypasses most higher-level type safety.

## `sources/bpf-next/fs/dlm/plock.c`
- Purpose: kernel/userspace bridge for POSIX file locks managed through DLM, using a misc device and paired request/reply lists.
- Important symbols: `struct plock_op`, `struct plock_async_data`, queues `send_list`/`recv_list`, device ops `dev_read()`/`dev_write()`/`dev_poll()`, exported functions `dlm_posix_lock/unlock/cancel/get()`.
- Dependencies: VFS lock helpers, `linux/dlm_plock.h` ABI structs, lockspace lookup APIs, tracepoints.
- Integration role: kernel lock requests are serialized into `struct dlm_plock_info` for a userspace daemon; replies complete waits or invoke async callbacks for NFS-style deferred grants.
- Risks: matching waiters is field-heavy and order-sensitive; interrupted blocking locks trigger a best-effort cancel protocol; async callback path warns about dangling locks if post-grant notification fails.
- Study notes: close-triggered unlocks (`DLM_PLOCK_FL_CLOSE`) are fire-and-forget and do not wait for userspace replies.

## `sources/bpf-next/fs/dlm/rcom.c`
- Purpose: builds, sends, and receives DLM recovery communications (RCOM) such as STATUS, NAMES, LOOKUP, and LOCK copy messages.
- Important symbols: `create_rcom()` / `create_rcom_stateless()`, `dlm_rcom_status()`, `dlm_rcom_names()`, `dlm_send_rcom_lookup()`, `dlm_send_rcom_lock()`, `dlm_receive_rcom()`.
- Dependencies: `midcomms` for stateful/reliable sends, `lowcomms` for stateless sends, recovery helpers, directory/master lookup functions, slot serialization from `member.c`.
- Integration role: the control plane for recovery barriers and master/lock reconstruction, with sync-reply tracking via `ls_rcom_seq`, `LSFL_RCOM_WAIT`, and `ls_recover_buf`.
- Risks: synchronous retry-on-timeout loops can spin during unstable cluster conditions; message acceptance is gated by recovery phase bits and sequence numbers, so stale replies are deliberately dropped.
- Study notes: STATUS uses stateless lowcomms because early version-detection RCOMs are intentionally outside the midcomms retransmit layer.

## `sources/bpf-next/fs/dlm/rcom.h`
- Purpose: declarations for recovery communication send/receive helpers.
- Important symbols: status/names/lookup/lock senders, `dlm_receive_rcom()`, `dlm_send_ls_not_ready()`.
- Dependencies: opaque DLM lockspace/resource/lock structs and `struct dlm_rcom`.
- Integration role: used by recovery, receive dispatch, and lock master migration code.
- Risks: none in-file; behavior is tightly coupled to recovery stage gating in `rcom.c`.
- Study notes: API separates normal recovery traffic from the special “lockspace not ready” reply path.

## `sources/bpf-next/fs/dlm/recover.c`
- Purpose: implements recovery waits/barriers, remastering, lock copy replay, LVB repair, conversion cleanup, and inactive-resource cleanup.
- Important symbols: `dlm_wait_function()`, `dlm_recover_members_wait()`, `dlm_recover_masters()`, `dlm_recover_locks()`, `dlm_recovered_lock()`, `dlm_recover_rsbs()`, `dlm_clear_inactive()`.
- Dependencies: `rcom` for status/lookups/lock copies, membership helpers, directory logic, lock/resource internals, `lowcomms` only indirectly via recovery flows.
- Integration role: recovery engine beneath `recoverd`: tracks outstanding master lookups with an xarray, tracks outstanding lock-copy replies with `recover_list`, and finalizes master-side RSB state after the barrier.
- Risks: many paths rely on precise flag transitions (`RSB_NEW_MASTER`, `RSB_NEW_MASTER2`, `RSB_RECOVER_*`); recovery aborts must clear xarray/list state correctly to avoid leaked holds; LVB selection rules are subtle and mode-dependent.
- Study notes: there are two distinct outstanding-work trackers: xarray for master lookup replies keyed by `res_id`, and list-based tracking for lock-copy reply counts.

## `sources/bpf-next/fs/dlm/recover.h`
- Purpose: exports recovery waits and reconstruction primitives.
- Important symbols: status setters/getters, barrier wait helpers, master/lock recovery, `dlm_recovered_lock()`, `dlm_recover_rsbs()`, inactive purge.
- Dependencies: opaque `struct dlm_ls`, `struct dlm_rcom`, `struct dlm_rsb`.
- Integration role: used by `recoverd`, `rcom`, and lock processing.
- Risks: none in-file; callers must obey recovery-thread assumptions, especially for `dlm_wait_function()`.
- Study notes: header exposes both coarse phase waits and fine-grained per-reply completion hooks.

## `sources/bpf-next/fs/dlm/recoverd.c`
- Purpose: recovery daemon thread orchestration for a lockspace.
- Important symbols: `ls_recover()`, `do_ls_recovery()`, kthread entry `dlm_recoverd()`, start/stop/suspend/resume helpers, root/master list snapshot builders.
- Dependencies: membership, directory, AST callback suspension, recovery core, requestqueue draining, lock waiters, lowcomms-facing membership changes.
- Integration role: serializes the full recovery pipeline, controls `ls_in_recovery`, toggles `LSFL_RUNNING`/`LSFL_RECOVER_LOCK`, and re-enables message processing only after barriers and queue draining finish.
- Risks: recovery sequencing is highly stateful; errors after partial progress can leave work to the next iteration; list snapshots hold RSB references and must always be released on failure paths.
- Study notes: `enable_locking()` intentionally suspends recv while clearing recovery lock and resuming timers to avoid requestqueue races.

## `sources/bpf-next/fs/dlm/recoverd.h`
- Purpose: declarations for the recovery daemon lifecycle helpers.
- Important symbols: `dlm_recoverd_start/stop/suspend/resume`.
- Dependencies: opaque `struct dlm_ls`.
- Integration role: used by lockspace lifecycle and stop/start recovery control.
- Risks: none in-file.
- Study notes: suspend/resume is mutex-based around `ls_recoverd_active`, not thread stop/start.

## `sources/bpf-next/fs/dlm/requestqueue.c`
- Purpose: queues normal DLM messages received while a lockspace is stopped for recovery, then replays or purges them later.
- Important symbols: `struct rq_entry`, `dlm_add_requestqueue()`, `dlm_process_requestqueue()`, `dlm_purge_requestqueue()`.
- Dependencies: `dlm_receive_message_saved()`, membership/removal checks, directory mode checks, recovery flags/locks in `struct dlm_ls`.
- Integration role: buffers in-flight user-level lock messages across recovery windows so transport can continue while lock processing is suspended.
- Risks: replay occurs under periodic unlock/reschedule windows and can abort if locking stops again; purge rules are semantic, not just age-based, especially for directory operations and no-directory mode.
- Study notes: each queued message stores a truncated `recover_seq` and an inline copy of variable-length `m_extra`.

## `sources/bpf-next/fs/dlm/requestqueue.h`
- Purpose: public API for requestqueue operations.
- Important symbols: add/process/purge declarations plus `dlm_wait_requestqueue()`.
- Dependencies: `struct dlm_ls`, `struct dlm_message`.
- Integration role: called from receive and recovery paths.
- Risks: `dlm_wait_requestqueue()` is declared but not implemented in the visible subset, so cross-file verification is needed in the full tree.
- Study notes: queueing is recovery-specific, not a general transport backlog.

## `sources/bpf-next/fs/dlm/user.c`
- Purpose: userspace ABI for DLM lockspaces and lock operations via misc devices, plus AST/BAST delivery back to processes.
- Important symbols: compat structs (`dlm_write_request32`, `dlm_lock_result32`), `dlm_user_add_ast()`, device ops `device_open/read/write/close/poll`, control/monitor devices, lockspace create/remove helpers.
- Dependencies: miscdevice, userspace ABI headers (`linux/dlm_device.h`), lockspace/lock/user helpers, `lvb_table.h`, callback allocation from `memory.c`.
- Integration role: translates device writes into lock/unlock/deadlock/purge/create/remove operations; translates queued callbacks into `struct dlm_lock_result` records returned on read.
- Risks: ABI handling is delicate across compat/native layouts and pointer fields; closing races are guarded by proc flags and `ls_clear_proc_locks`; monitor-device semantics affect cluster shutdown behavior when `dlm_controld` disappears.
- Study notes: end-of-life lock detection (`lkb_is_endoflife()`) is important because the kernel keeps the LKB alive until the final AST is read even when the user-visible lock is no longer usable.

## `sources/bpf-next/fs/dlm/user.h`
- Purpose: user-interface declarations for AST injection, device lifecycle, and daemon availability checks.
- Important symbols: `dlm_user_add_ast()`, `dlm_user_init/exit()`, `dlm_device_deregister()`, `dlm_user_daemon_available()`.
- Dependencies: opaque DLM lock/lockspace structs.
- Integration role: imported by lock/core code and module init/exit paths.
- Risks: none in-file.
- Study notes: exposed API is small because most ABI logic is internal to `user.c`.

## `sources/bpf-next/fs/dlm/util.c`
- Purpose: normalizes selected errno values for stable on-wire encoding across architectures.
- Important symbols: fixed wire errno constants like `DLM_ERRNO_EDEADLK`, `to_dlm_errno()`, `from_dlm_errno()`.
- Dependencies: standard errno values; included by recovery/comms code that serializes status.
- Integration role: preserves protocol compatibility where Linux errno numbers differ by architecture for higher values.
- Risks: only a subset of errnos is normalized; unknown values pass through unchanged, so callers must know whether raw passthrough is safe on the wire.
- Study notes: this is ABI-relevant for any DLM message carrying errno semantics.

## `sources/bpf-next/fs/dlm/util.h`
- Purpose: declarations for errno translation helpers.
- Important symbols: `to_dlm_errno()`, `from_dlm_errno()`.
- Dependencies: none in-file.
- Integration role: shared by code that serializes/deserializes DLM status/error fields.
- Risks: none in-file.
- Study notes: very small header, but protocol-significant.

## `sources/bpf-next/fs/drop_caches.c`
- Purpose: implements `/proc/sys/vm/drop_caches`, allowing manual pagecache and slab reclamation.
- Important symbols: `sysctl_drop_caches`, `drop_pagecache_sb()`, `drop_caches_sysctl_handler()`, `drop_caches_table`, `init_vm_drop_caches_sysctls()`.
- Dependencies: VFS inode/superblock traversal, MM reclaim helpers (`invalidate_mapping_pages`, `drop_slab`, `lru_add_drain_all`), sysctl registration.
- Integration role: sysctl write handler drives whole-system cache dropping and emits VM event counters.
- Risks: intentionally global and disruptive; iterates all superblocks/inodes with careful refcounting and rescheduling to avoid softlockups; mode bits allow suppressing repeated logs via bit 4.
- Study notes: accepted values are constrained by `extra1 = SYSCTL_ONE` and `extra2 = SYSCTL_FOUR`, so valid writes are 1..4 with bitwise semantics inside the handler.

## `sources/bpf-next/fs/ecryptfs/Kconfig`
- Purpose: Kconfig definitions for the eCryptfs filesystem and optional userspace messaging channel.
- Important symbols/config: `ECRYPT_FS` tristate depends on `KEYS && CRYPTO && (ENCRYPTED_KEYS || ENCRYPTED_KEYS=n)` and selects `CRYPTO_ECB`, `CRYPTO_CBC`, `CRYPTO_LIB_MD5`; `ECRYPT_FS_MESSAGING` bool depends on `ECRYPT_FS`.
- Dependencies: kernel config system and crypto/keyring subsystems.
- Integration role: drives whether `fs/ecryptfs` builds and whether miscdevice-style messaging support is compiled.
- Risks: help text makes clear userspace components are required; enabling messaging expands user/kernel ABI surface via `/dev/ecryptfs`.
- Study notes: the dependency `(ENCRYPTED_KEYS || ENCRYPTED_KEYS=n)` is a common Kconfig pattern allowing both built-in and absent cases while excluding module mismatch.

## `sources/bpf-next/fs/ecryptfs/Makefile`
- Purpose: build composition for the eCryptfs module/object.
- Important symbols/config: `obj-$(CONFIG_ECRYPT_FS) += ecryptfs.o`; base object list in `ecryptfs-y`; conditional additions in `ecryptfs-$(CONFIG_ECRYPT_FS_MESSAGING)`.
- Dependencies: Kconfig symbols above.
- Integration role: defines the exact translation units linked into `ecryptfs.o`, with messaging objects only when the messaging option is enabled.
- Risks: object ordering can matter for init/exit references and symbol resolution, though nothing unusual is visible here.
- Study notes: messaging support is isolated to `messaging.o` and `miscdev.o`, which is useful when tracing ABI-specific code paths.
