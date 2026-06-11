## `sources/bpf-next/fs/dlm/debug_fs.c`
- Purpose: exposes DLM internal state through `debugfs`, mainly resource/lock table dumps (`format1`..`format4`), waiter inspection/mutation, and per-node midcomms diagnostics.
- Important symbols: `print_format{1,2,3,4}*()` render different views of `dlm_rsb`/`dlm_lkb`; `table_seq_*()` iterates either `ls_slow_active` or `ls_slow_inactive`; `waiters_read/write()` inspects and injects waiter state; `dlm_rawmsg_write()` sends raw midcomms payloads if size is between `sizeof(struct dlm_header)` and `PAGE_SIZE`.
- Configuration/surfaces: root dirs are `debugfs_create_dir("dlm", NULL)` and `"comms"` beneath it; per-lockspace files include `<ls>`, `<ls>_locks`, `<ls>_all`, `<ls>_toss`, `<ls>_waiters`; per-node comms files include `state`, `flags`, `send_queue_count`, `version`, `rawmsg`.
- Dependencies: uses `struct dlm_ls/dlm_rsb/dlm_lkb` from `dlm_internal.h`, recovery helpers from `lock.c`, and midcomms accessors from `midcomms.h`; relies on `seq_file`, `debugfs`, and kernel locking (`mutex`, spinlocks, `read_lock_bh`).
- Integration role: this is the operator/debug entrypoint for live lockspace state, including inactive toss-list resources and synthetic test injection via `dlm_debug_add_lkb*`.
- Risks: `table_write2()` parses `lkb_flags` then `lkb_nodeid`, but calls `dlm_debug_add_lkb(ls, ..., lkb_flags, lkb_nodeid, ...)` while the callee signature is `(nodeid, dflags, status)` in `lock.c`/`lock.h`; that appears to swap nodeid and flags for injected debug locks.
- Study notes: format 3 is the densest forensic dump; format 4 is specifically for inactive/tossed rsbs; `debug_buf` is global and serialized with `debug_buf_lock`, so waiter dumps are intentionally single-reader.

## `sources/bpf-next/fs/dlm/dir.c`
- Purpose: owns directory-node mapping and directory recovery, i.e. deciding which node tracks the master of each resource and reconstructing that mapping after failures.
- Important symbols: `dlm_hash2nodeid()` maps a resource hash to a node using upper 16 bits and `ls_total_weight`; `dlm_recover_directory()` pulls remote master-name lists with `dlm_rcom_names()` and reconciles them through `dlm_master_lookup()`; `dlm_copy_master_names()` streams locally mastered resource names back to another node during directory recovery.
- Data structures: `struct dlm_dir_dump` tracks multi-message directory dumps per requesting node, including initial recovery sequence and the last emitted `res_masters_list` position.
- Dependencies: depends on lockspace membership (`ls_nodes`, `ls_node_array`, `ls_total_weight`), resource lookup (`dlm_search_rsb_tree()`), remote recovery messaging (`dlm_rcom_names()`), and master reconciliation (`dlm_master_lookup()`).
- Integration role: bridges steady-state hashing with recovery-time reconstruction. `lock.c` computes `res_dir_nodeid` from the same hash path and later depends on directory replies to validate or repair `res_master_nodeid`.
- Risks: correctness depends on `ls_masters_list` stability plus `ls_recover_seq`; the code sanity-checks both and drops/restarts per-node dump context on mismatch, which suggests stale or overlapping dumps are a known hazard. `find_rsb_root()` falls back from rsbtbl to `ls_masters_list`, so callers must tolerate resources not currently hashed but still tracked for recovery.
- Study notes: the wire format for name dumps is explicit here: repeated `__be16 namelen + name`, `0x0000` for end-of-buffer, `0xFFFF` for end-of-dump.

## `sources/bpf-next/fs/dlm/dir.h`
- Purpose: public interface for directory logic used by other DLM units.
- Important symbols: exports `dlm_hash2nodeid()`, `dlm_dir_nodeid()`, directory recovery entrypoints, and `dlm_copy_master_names()`.
- Dependencies: this header is minimal and assumes `struct dlm_ls`, `struct dlm_rsb`, and `struct list_head` are already visible from broader DLM headers.
- Integration role: lets `lock.c`, recovery code, and lockspace setup share a single directory API instead of open-coding hash/master ownership.
- Risks: no local invariants are documented here; callers need to know from implementation that `dlm_copy_master_names()` is stateful across messages.
- Study notes: use this as the directory surface map; most of the behavioral detail lives in `dir.c`.

## `sources/bpf-next/fs/dlm/dlm_internal.h`
- Purpose: central internal ABI for the DLM implementation: core structs, packet formats, bit definitions, logging helpers, and inline flag accessors.
- Important symbols: `struct dlm_ls`, `struct dlm_rsb`, `struct dlm_lkb`, `struct dlm_member`, on-wire `struct dlm_header/message/rcom/opts`, lock status constants, rsb flag enum, lockspace state bits (`LSFL_*`), recovery status bits (`DLM_RS_*`), and inline flag encoders like `dlm_iflags_val()`.
- Configuration: `CONFIG_DLM_DEBUG` gates debugfs APIs; `DLM_HEADER_MAJOR/MINOR`, `DLM_VERSION_3_1/3_2`, and `DLM_HEADER_SLOTS` define protocol compatibility; `DLM_LOCKSPACE_LEN`, `DLM_RESNAME_MAXLEN`, and LVB-related constants control sizing across the subsystem.
- Dependencies: includes both Linux kernel primitives and the UAPI DLM headers; nearly every `.c` file in this subset includes it first.
- Integration role: establishes the memory and wire contracts that all higher-level logic manipulates. `lock.c` and `debug_fs.c` are essentially consumers of these struct layouts and bit conventions.
- Risks: several fields intentionally encode state oddly, especially `res_nodeid` (`-1` unset, `0` local, `>0` remote) versus `res_master_nodeid` (`0` unset, actual node otherwise). The TODO comment says this duplication should be removed, which marks it as a persistent complexity source.
- Study notes: for understanding behavior, start with the `dlm_lkb` and `dlm_rsb` comments; they explain master/process/local copies and the refcount/list model better than call sites do.

## `sources/bpf-next/fs/dlm/lock.c`
- Purpose: main DLM engine. It implements local/user lock APIs, resource discovery/creation, queueing/grant rules, remote messaging, reply handling, recovery of in-flight operations, and purge/rebuild logic.
- Important symbols: stage split is explicit in the file header: `dlm_lock/unlock` -> `request|convert|unlock|cancel_lock` -> `_request|...` -> `do_request|...`; rsb lifecycle centers on `find_rsb*()`, `deactivate_rsb()`, `dlm_rsb_scan()`; lock queues are managed by `add_lkb()/del_lkb()/grant_lock()/revert_lock()/remove_lock()`.
- Locking semantics: `__dlm_compat_matrix` and `dlm_lvb_operations` encode grant compatibility and LVB transfer rules; `_can_be_granted()` plus `can_be_granted()` enforce VMS-style queue ordering, `QUECVT`, `EXPEDITE`, conversion-deadlock handling, and alternate modes (`ALTPR`, `ALTCW`).
- Messaging/integration: remote operations serialize to `struct dlm_message` via `create_message()/send_args()/send_common()` and are rehydrated in `receive_*()` handlers. Directory integration flows through `set_master()`, `send_lookup()`, `receive_lookup[_reply]()`, and `dlm_master_lookup()`.
- Recovery role: waiter recovery (`dlm_recover_waiters_pre/post()`), dead-node lock purge (`dlm_recover_purge()`), post-recovery granting (`dlm_recover_grant()`), and master/process copy reconstruction (`dlm_recover_master_copy()`, `dlm_recover_process_copy()`) all live here.
- User-space path: `dlm_user_*()` wraps the same core engine with `struct dlm_user_args`, per-process lock tracking, orphan adoption/purge, and fake AST/BAST placeholders.
- Debug hooks: `dlm_debug_add_lkb()` and `dlm_debug_add_lkb_to_waiters()` intentionally let debugfs synthesize locks/waiters directly into live structures.
- Risks: this file mixes many state machines at once: rsb active/inactive transitions, local vs master vs process copy lkbs, overlapping unlock/cancel, async grant/BAST delivery, and recovery-time fake replies. The hardest invariants are around waiter refcounts/list membership and the dual master fields (`res_nodeid`/`res_master_nodeid`).
- Study notes: trace the normal remote-request path first (`request_lock` -> `set_master` -> `send_request` -> `receive_request` -> `send_request_reply` -> `receive_request_reply`). Then study `find_rsb_dir()` and `deactivate_rsb()` to understand why inactive rsbs remain hashed.

## `sources/bpf-next/fs/dlm/lock.h`
- Purpose: exported internal interface for the lock engine and a few tiny helpers.
- Important symbols: publishes receive entrypoints (`dlm_receive_buffer`, `dlm_receive_message_saved`), recovery helpers, debug injection hooks, user-lock APIs, rsb/lkb ref helpers, and inline `is_master()`, `lock_rsb()`, `unlock_rsb()`.
- Dependencies: assumes `dlm_internal.h` types; acts as the bridge header for other DLM units that need lock/recovery services.
- Integration role: consolidates the callable surface of `lock.c`, which is otherwise too large to reason about from symbol names alone.
- Risks: signatures must stay consistent with debugfs callers; the `dlm_debug_add_lkb()` prototype matches `lock.c`, so the apparent bug is in the caller, not the interface.
- Study notes: `is_master()` is defined in terms of `res_nodeid == 0`, not `res_master_nodeid == our_nodeid`; that reflects the “odd” encoding described in `dlm_internal.h`.

## `sources/bpf-next/fs/dlm/lockspace.c`
- Purpose: creates, registers, starts, stops, and releases lockspaces; owns global lockspace lists, sysfs/kobject integration, and thread/lifetime orchestration.
- Important symbols: `new_lockspace()` allocates and initializes `struct dlm_ls`; `release_lockspace()` performs orderly shutdown; `dlm_find_lockspace_{global,local,device}()` and `dlm_put_lockspace()` manage lookup refs; `do_uevent()` coordinates with userspace control (`dlm_controld`) through sysfs and uevents.
- Configuration/surfaces: sysfs attrs include `control`, `event_done`, `id`, `nodir`, `recover_status`, `recover_nodeid`; `dlm_kset` names the sysfs namespace; `DLM_LSFL_FS` and `DLM_LSFL_SOFTIRQ` alter lockspace behavior during creation.
- Dependencies: ties together midcomms, callback worker setup, recoverd thread, user daemon availability, requestqueue cleanup, member management, and debugfs creation/removal.
- Integration role: this is the subsystem root object manager. `lock.c` assumes `dlm_ls` fields and worker/timer primitives are already initialized here, while recovery/userland coordination starts here via uevents and sysfs writes.
- Risks: lifetime ordering is subtle. Startup waits for recoverd to acquire `ls_in_recovery`; shutdown must stop recoverd, block timers, deregister device/debugfs, purge pending queues, and only then defer final free via `ls_free_work`. The code uses both `ls_create_count` and `ls_count`, so ref/ownership bugs would be costly.
- Study notes: `new_lockspace()` is the best map of `struct dlm_ls` initialization. The release path also shows which subsystems are considered externally visible versus purely internal.

## `sources/bpf-next/fs/dlm/lockspace.h`
- Purpose: small public header for lockspace lifecycle and lookup functions.
- Important symbols: `DLM_LSFL_FS`, init/exit functions, the three lockspace lookup helpers, `dlm_put_lockspace()`, `dlm_stop_lockspaces()`, and `dlm_new_user_lockspace()`.
- Dependencies: relies on external DLM/UAPI types like `dlm_lockspace_t` and `struct dlm_lockspace_ops`.
- Integration role: exposes the minimal lockspace management API to the rest of the subsystem without pulling in `lockspace.c` internals.
- Risks: only `dlm_new_user_lockspace()` is declared here in this subset, while `dlm_new_lockspace()` is implemented in `lockspace.c`; callers outside the prompt may include a different declaration path.
- Study notes: treat this as the narrow creation/lookup contract; the real semantics are in `lockspace.c` and `dlm_internal.h`.
