## `sources/bpf-next/ipc/util.c`
- Purpose: core SysV IPC helper implementation for sem/msg/shm object lifecycle, permission checks, ID allocation, procfs iteration, and RCU/refcount cleanup. It centralizes logic shared by `sys_msgget`, `sys_semget`, and `sys_shmget`.
- Important symbols/config: `ipc_init()` registers subsystem init via `device_initcall`; `ipc_init_ids()` sets up `rwsem`, `idr`, and key `rhashtable`; `ipc_addid()`, `ipc_rmid()`, `ipc_set_key_private()` manage object membership; `ipcget_*()` select create-vs-lookup flows; `ipcperms()` combines mode bits, ownership, capabilities, and LSM hook `security_ipc_permission()`. `CONFIG_PROC_FS`, `CONFIG_CHECKPOINT_RESTORE`, and `CONFIG_ARCH_WANT_IPC_PARSE_VERSION` gate notable paths.
- Dependencies: relies on `idr`, `rhashtable`, RCU, spinlocks, rwsems, procfs `seq_file`, audit hooks, namespaces, and security/capability helpers. Calls subsystem-specific ops via `struct ipc_ops`.
- Integration role: this is the common synchronization and lookup layer beneath higher-level semaphore/message/shared-memory code. `/proc/sysvipc/*` iteration is also built here through `ipc_init_proc_interface()` and `sysvipc_proc_seqops`.
- Risks: correctness depends on strict lock ordering and split lockless/locked phases; comments explicitly warn that objects become discoverable immediately after `idr` insertion, so partial initialization would be unsafe. `deleted` plus refcount/RCU protect RMID races, but misuse by callers would be subtle. `ipc_search_maxidx()` is performance-sensitive and only valid under `ids->rwsem`.
- Study notes: track the create path `ipcget()` -> `ipcget_new/public()` -> `ops->getnew()` / `ipc_check_perms()`. Also follow proc iteration: `start()` takes `rwsem`, `sysvipc_find_ipc()` acquires RCU + object lock, and `ipc_unlock()` drops both.

## `sources/bpf-next/ipc/util.h`
- Purpose: shared IPC utility interface and inline helpers for SysV IPC object IDs, permissions, refcount/RCU lifetime, and optional compat/proc helpers.
- Important symbols/config: `IPCMNI_SHIFT`, `IPCMNI_EXTEND_SHIFT`, `ipcid_to_idx()`, `ipcid_to_seqx()`, `ipcid_seq_max()` define ID packing. `CONFIG_SYSVIPC_SYSCTL` switches between runtime and fixed IPCMNI sizing. `struct ipc_params` and `struct ipc_ops` define the common `ipcget()` contract. `CONFIG_SYSVIPC`, `CONFIG_PROC_FS`, `CONFIG_COMPAT`, and `CONFIG_ARCH_WANT_IPC_PARSE_VERSION` expose conditional APIs.
- Dependencies: includes namespace, PID, IPC, compat, and syscall headers; exported prototypes tie into sem/msg/shm implementations and compat syscall shims.
- Integration role: `util.c` implements most non-inline declarations here, while sem/msg/shm code consume these helpers to share allocation, lookup, permission, and procfs logic.
- Risks: many functions document preconditions instead of enforcing them, especially lock requirements for `ipc_addid()`, `ipc_rmid()`, `ipc_set_key_private()`, and `ipc_valid_object()`. Misuse would create hard-to-debug races rather than immediate failures.
- Study notes: the inline helpers are small but semantically important: `ipc_unlock()` couples object unlock with `rcu_read_unlock()`, and `ipc_get_maxidx()` intentionally trusts cached state instead of scanning.

## `sources/bpf-next/kernel/Makefile`
- Purpose: top-level `kernel/` build manifest selecting core kernel objects/subdirectories and per-object instrumentation/sanitizer flags.
- Important symbols/config: `obj-y` establishes unconditional core objects and subdirs; many `obj-$(CONFIG_...)` lines gate features like audit, BPF, tracing, cgroups, KUnit tests, and crash/kexec support. Per-file overrides such as `KCOV_INSTRUMENT_softirq.o := n`, `KASAN_SANITIZE_kcov.o := n`, and `CFLAGS_kcov.o := ...` tune instrumentation safety. Custom rules generate `config_data.gz` and `kheaders_data.tar.xz`.
- Dependencies: uses Kbuild primitives like `if_changed`, `filechk`, `cmd_and_savecmd`, `FORCE`, generated-file dependencies, and `find`-based source/header list builders.
- Integration role: this file is what includes `audit.o`, `auditfilter.o`, and optionally `acct.o`; without the right `CONFIG_*` selections those compilation units do not enter the kernel build.
- Risks: instrumentation exclusions are policy, not syntax; changing them can cause recursion, performance collapse, or invalid noinstr/interrupt behavior. Generated-target rules for kheaders are sensitive to source/header list accuracy and symlink changes.
- Study notes: for this subset, note `obj-$(CONFIG_BSD_PROCESS_ACCT) += acct.o`, `obj-$(CONFIG_AUDIT) += audit.o auditfilter.o`, and `obj-$(CONFIG_AUDITSYSCALL) += auditsc.o audit_watch.o audit_fsnotify.o audit_tree.o`.

## `sources/bpf-next/kernel/acct.c`
- Purpose: BSD process accounting implementation, including sysctl tuning, enabling/disabling via `acct(2)`, namespace-scoped accounting targets, and per-exit record generation/writing.
- Important symbols/config: `acct_parm[3]` drives suspend/resume thresholds and recheck interval; `struct bsd_acct_struct` holds pin, file, namespace, work item, completion, active state, and staged `acct_t`. `acct_on()` installs a new accounting file; `SYSCALL_DEFINE1(acct)` toggles accounting; `acct_collect()` accumulates process stats; `acct_process()` walks namespace ancestry to emit records. `CONFIG_SYSCTL` gates `/proc/sys/kernel/acct`.
- Dependencies: file/path APIs, fs pinning, PID namespaces, workqueues, task CPU accounting, VM/VMA iteration, credentials scoping, and the `acct.h` on-disk record format/version macros.
- Integration role: activated from the `acct` syscall and consumed on task exit paths through `acct_collect()` and `acct_process()`. Namespace chaining means an exiting task can emit to multiple ancestor namespaces with active accounting.
- Risks: concurrency around namespace `bacct` replacement is careful but nontrivial (`acct_get()`, RCU, `count`, mutex revalidation). Write path intentionally ignores some failures and skips writes on frozen filesystems. Record format encoding (`encode_comp_t`, `encode_comp2_t`, `encode_float`) is ABI-sensitive.
- Study notes: read `fill_ac()` closely; it stages the whole record under the accounting mutex before writeback, and version-dependent field layout changes matter for compatibility.

## `sources/bpf-next/kernel/async.c`
- Purpose: generic asynchronous boot-time work scheduler with ordering enforced by monotonic “cookies” and domain-scoped synchronization.
- Important symbols/config: `async_cookie_t next_cookie`, `MAX_WORK`, `ASYNC_COOKIE_MAX`, default domain `async_dfl_domain`, global/domain pending lists, and `async_wq`. Scheduling entry points are `async_schedule_node_domain()`, `async_schedule_node()`, and `async_schedule_dev_nocall()`. Synchronization uses `async_synchronize_cookie_domain()` and `async_synchronize_full_domain()`.
- Dependencies: unbound workqueues, wait queues, spinlocks, atomic counters, NUMA-aware `queue_work_node()`, and `current_wq_worker()` for `current_is_async()`.
- Integration role: lets init code defer independent work while later synchronizing before externally visible ordering points. Domains allow finer-grained barriers than a global flush.
- Risks: fallback-to-synchronous execution on allocation pressure or `MAX_WORK` overflow changes timing semantics and can hide latency bugs. Ordering depends on list insertion and `lowest_in_progress()` rather than task completion counters alone. `next_cookie` is global and monotonic but not domain-specific.
- Study notes: the core lifecycle is schedule -> work runs -> remove from pending lists -> wake waiters. The visible ordering guarantee is provided by callers choosing the right synchronization point, not by the worker itself.

## `sources/bpf-next/kernel/audit.c`
- Purpose: main kernel audit transport/control layer: netlink interface, auditd connection tracking, queueing/backpressure, record formatting buffers, feature/state changes, loginuid handling, and miscellaneous audit logging helpers.
- Important symbols/config: global state includes `audit_enabled`, `audit_failure`, rate/backlog limits, `auditd_conn`, three skb queues (`audit_queue`, `audit_retry_queue`, `audit_hold_queue`), and `kauditd_task`. Control paths include `audit_receive_msg()` for netlink commands, `auditd_set()/auditd_reset()` for daemon connection state, `audit_log_start()/audit_log_end()` for record assembly, and `audit_set_loginuid()`. Boot/setup hooks: `audit_init()` via `postcore_initcall`, `audit=` and `audit_backlog_limit=` via `__setup`.
- Dependencies: netlink, per-net namespace state, PID/user namespaces, LSM secctx APIs, tty/mm/path helpers, skbuff management, kernel threads, and many audit subsystem helpers declared in `audit.h`.
- Integration role: this is the audit subsystem hub. Other kernel code calls `audit_log*`, `audit_filter()`, `audit_signal_info()`, and task/session helpers; userspace talks to it through `NETLINK_AUDIT`.
- Risks: queue/backlog behavior is subtle: producers may block, drop, printk-fallback, or panic depending on config and context. Connection state is RCU-protected and reset on unicast errors; mishandling could leak net refs or lose records. Record formatting spans multiple skbs with shared timestamp/serial, so consumers depend on stable framing.
- Study notes: follow the hot path `audit_log_start()` -> append data -> `audit_log_end()` -> `kauditd_thread`. For control flow, `audit_receive()` serializes with `audit_ctl_lock()` to avoid reentrancy and owner self-deadlock.

## `sources/bpf-next/kernel/audit.h`
- Purpose: internal audit subsystem header defining `audit_context`, rule/list support types, watch/tree interfaces, and cross-file helper prototypes.
- Important symbols/config: `enum audit_state`, `struct audit_entry`, `struct audit_names`, `struct audit_stamp`, and especially `struct audit_context`, which stores syscall/io_uring audit state, collected paths, credentials, tree/watch references, and feature-specific unions (IPC, MQ, capset, mmap, openat2, execve, module, time). `AUDIT_NAMES` fixes the count of preallocated path slots.
- Dependencies: kernel fs/audit/security/skbuff/tty headers plus UAPI types like `mqd_t` and `struct open_how`. `CONFIG_AUDITSYSCALL` toggles many rule/tree/watch helpers between real declarations and inert stubs.
- Integration role: shared contract between `audit.c`, `auditfilter.c`, watch/tree/fsnotify helpers, and syscall auditing code not shown here. The context layout is central to how audit state survives across syscall entry/exit.
- Risks: the header exposes many lifetime-sensitive pointers and list anchors; much of the discipline is external. The large anonymous union means field validity is type-dependent and easy to misuse if call sites disagree on `context->type`.
- Study notes: `audit_context` is the struct to map before reading other files. The stubbed-out `CONFIG_AUDITSYSCALL` alternatives also show which features are optional rather than core.

## `sources/bpf-next/kernel/audit_fsnotify.c`
- Purpose: fsnotify-backed tracking for `AUDIT_EXE` path rules, keeping stored executable path metadata aligned with inode changes and auto-removing invalidated rules.
- Important symbols/config: `struct audit_fsnotify_mark` stores child path, `(dev, ino)`, attached fsnotify mark on the parent directory, and owning `audit_krule`. `audit_alloc_mark()` builds a mark for a path; `audit_mark_handle_event()` updates `(dev, ino)` on create/move/delete events or auto-removes rules on self-delete/unmount/move-self. `audit_fsnotify_init()` is a `device_initcall`.
- Dependencies: fsnotify backend, path lookup via `kern_path_parent()`, audit rule deletion/logging, and audit config-change record helpers.
- Integration role: `auditfilter.c` uses `audit_alloc_mark()` for `AUDIT_EXE` fields, and `audit_watch.c` uses `audit_mark_compare()` / `audit_mark_path()` / `audit_remove_mark()`.
- Risks: marks are attached to parent directories while storing child metadata, so correctness depends on `audit_compare_dname_path()` matching the last path component. Auto-removal is destructive and triggered by fs events; transient rename/delete scenarios need careful reasoning.
- Study notes: separate this from `audit_watch.c`: both use fsnotify, but this file is specifically for executable-path matching, not general watched-rule parents.

## `sources/bpf-next/kernel/audit_tree.c`
- Purpose: recursive directory tree audit tagging using fsnotify marks and chunked inode ownership structures, with deferred pruning when watched roots disappear.
- Important symbols/config: `struct audit_tree` models a watched tree root/path and linked rules; `struct audit_chunk` ties an inode/mark to one or more owning trees; `struct audit_tree_mark` wraps the fsnotify mark. Core flows are `audit_make_tree()`, `audit_add_tree_rule()`, `audit_remove_tree_rule()`, `audit_tree_lookup()`, `audit_trim_trees()`, `audit_tag_tree()`, and prune helpers (`prune_thread`, `evict_chunk()`, `prune_one()`).
- Dependencies: fsnotify, path/mount traversal (`collect_paths`, `path_is_under`), refcounting/RCU, audit filter mutex, kernel thread pruning, and hash-based lookup keyed by inode fsnotify-mark address.
- Integration role: used by audit rule code for `AUDIT_DIR`-style subtree matching and by runtime inode filtering paths through `audit_tree_lookup()` and `audit_tree_match()`.
- Risks: this is heavily concurrency-sensitive. It combines RCU readers, `hash_lock`, fsnotify group locking, rule lists, and delayed pruning; incorrect ordering would corrupt tree/chunk ownership. The high-bit tagging in `owners[].index` is compact but subtle. Cleanup paths intentionally split “tagged” vs “untagged” chunks.
- Study notes: start with the comment block on list/refcount relationships; it is essential. Then trace add/remove: rule creation builds `audit_tree`, tags mount path chunks, later fsnotify mark freeing triggers `evict_chunk()` and rule removal/pruning.

## `sources/bpf-next/kernel/audit_watch.c`
- Purpose: inode watch implementation for non-recursive audit path rules, maintaining per-parent fsnotify marks and per-child watch objects that map paths to `(dev, ino)` for inode-hash filtering.
- Important symbols/config: `struct audit_watch` holds path, device/inode identity, parent link, and attached rules; `struct audit_parent` owns a parent-directory fsnotify mark plus child watch list. Key flows: `audit_to_watch()`, `audit_add_watch()`, `audit_remove_watch_rule()`, `audit_watch_handle_event()`, `audit_update_watch()`, `audit_remove_parent_watches()`, plus executable helpers `audit_dupe_exe()` and `audit_exe_compare()`.
- Dependencies: fsnotify backend, path lookup, audit inode hash lists from `audit.c`, rule duplication/free helpers from `auditfilter.c`, and executable-path marks from `audit_fsnotify.c`.
- Integration role: `auditfilter.c` uses it when parsing `AUDIT_WATCH` fields and when inserting/removing rules. Runtime matching later uses updated inode numbers instead of repeated path walks.
- Risks: updates replace rules rather than mutating them in place, to preserve RCU readers; partial failure in duplication causes rule removal. Parent/watch refcounting is manual and easy to break. Event-driven invalidation can race current auditing, hence the explicit `audit_filter_inodes()` call before destructive updates.
- Study notes: distinguish “parent” from “watch”: the parent is the fsnotify anchor on a directory, while each watch corresponds to one configured child path under that parent.

## `sources/bpf-next/kernel/auditfilter.c`
- Purpose: audit rule parsing, validation, insertion/removal, serialization back to userspace, and runtime filtering for non-syscall/global filter lists.
- Important symbols/config: global `audit_filter_list[]`, `audit_rules_list[]`, and `audit_filter_mutex`; rule translation via `audit_data_to_entry()` / `audit_krule_to_data()`; insertion/removal via `audit_add_rule()` / `audit_del_rule()`; listing via `audit_list_rules_send()`; runtime checks via `audit_filter()`. It also manages syscall-class expansion with `audit_register_class()` and rule update-on-LSM-policy-change via `audit_update_lsm_rules()`.
- Dependencies: audit core, watch/tree/exe helpers, RCU, LSM rule APIs, netlink reply helpers, namespace/socket headers, and inode-hash infrastructure.
- Integration role: this is the policy engine that connects userspace rule definitions to kernel-resident rule structures, including watch/tree/exe side structures. `audit.c` delegates `AUDIT_ADD_RULE`, `AUDIT_DEL_RULE`, and `AUDIT_LIST_RULES` here.
- Risks: parser validity is broad but field-specific; many combinations are rejected only here. Rules with watches/trees/exe marks allocate side objects that must be unwound carefully on error. Runtime `audit_filter()` only handles a subset of field types relevant to list-based filtering shown here; other matching paths are elsewhere.
- Study notes: useful reading order is `audit_to_entry_common()` -> `audit_data_to_entry()` -> `audit_add_rule()` -> `audit_filter()`. Also note the split between `audit_rules_list` for ordered admin views and `audit_filter_list` / inode hash buckets for runtime matching.
