## `sources/bpf-next/kernel/capability.c`
Purpose: core capability syscall and helper implementation for the kernel. It handles userspace `capget`/`capset`, capability checks against user namespaces, and inode/file-related privilege helpers.

Important symbols/configuration:
- `int file_caps_enabled = 1` plus `__setup("no_file_caps", ...)` provides a boot-time kill switch for file capabilities.
- `cap_validate_magic()` validates userspace capability ABI versions and chooses how many `u32` words to copy; it explicitly warns for v1/v2 legacy users.
- `SYSCALL_DEFINE2(capget, ...)` and `SYSCALL_DEFINE2(capset, ...)` are the userspace ABI entry points.
- `mk_kernel_cap()` reconstructs a 64-bit `kernel_cap_t` from legacy split fields and masks with `CAP_VALID_MASK`.
- `ns_capable_common()` centralizes current-task capability checks, including invalid-cap `BUG()` handling and `PF_SUPERPRIV` marking on success.
- `file_ns_capable()`, `capable_wrt_inode_uidgid()`, and `ptracer_capable()` are narrower helpers for file-open creds, inode UID/GID mapping, and ptrace checks.

Dependencies:
- Strongly coupled to LSM hooks via `security_capget()`, `security_capset()`, and `security_capable()`.
- Uses task/cred/RCU infrastructure, user namespace APIs, audit logging, and userspace copy helpers.

Integration role:
- This is the bridge between capability ABI semantics and current kernel security policy.
- Namespace-aware helpers are likely called throughout filesystem, procfs, ptrace, and mount/userns code.

Risks:
- ABI compatibility behavior intentionally truncates upper capability bits for old userspace during `capget`; this is fail-safe but can surprise legacy tools.
- `ns_capable_common()` treats invalid capability IDs as kernel-fatal via `BUG()`.
- Permission results depend on security module behavior, so callers must not assume pure capability-bit logic.

Study notes:
- The main distinction is between checking another task (`has_ns_capability*`) vs current task (`ns_capable*` / `capable()`).
- `capset` only permits modifying current task creds now; non-self pid targets are rejected with `-EPERM`.

## `sources/bpf-next/kernel/cfi.c`
Purpose: CFI failure reporting and CFI metadata support, including BPF JIT-related type hashes and trap-address lookup.

Important symbols/configuration:
- `bool cfi_warn __ro_after_init = IS_ENABLED(CONFIG_CFI_PERMISSIVE);` selects warn-vs-bug behavior after CFI violations.
- `report_cfi_failure()` logs the violating call site, optional target, and expected type hash, then returns either `BUG_TRAP_TYPE_WARN` or `BUG_TRAP_TYPE_BUG`.
- `DEFINE_CFI_TYPE(cfi_bpf_hash, __bpf_prog_runX)` and `DEFINE_CFI_TYPE(cfi_bpf_subprog_hash, __bpf_callback_fn)` publish type hashes for BPF JIT code to match indirect-call CFI expectations.
- Under `CONFIG_ARCH_USES_CFI_TRAPS`, `is_cfi_trap()` resolves whether an address belongs to `__kcfi_traps` in core kernel or module trap sections.
- Under `CONFIG_MODULES`, `module_cfi_finalize()` scans ELF sections to populate per-module `kcfi_traps` bounds.

Dependencies:
- Depends on Clang CFI/kCFI infrastructure, bug trap handling, ELF/module loader code, and BPF function type definitions.
- Uses RCU-safe module lookup in `is_module_cfi_trap()`.

Integration role:
- Central runtime reporting path for CFI violations.
- Supplies architecture-specific BPF JITs with canonical CFI type identifiers.
- Lets trap handlers distinguish intentional CFI trap sites from other addresses.

Risks:
- Trap lookup is linear over trap arrays; acceptable only if trap counts remain modest.
- `cfi_warn` being permissive changes violations from fatal to warning, which affects exploit resistance.
- BPF JIT correctness depends on matching these exported type hashes exactly.

Study notes:
- The two `extern typeof(*(fnptr)0)` declarations are fake function declarations used only to derive stable CFI type metadata.
- Module support is conditional and entirely section-name driven via `"__kcfi_traps"`.

## `sources/bpf-next/kernel/cgroup/Makefile`
Purpose: kbuild manifest for the `kernel/cgroup` subtree.

Important symbols/configuration:
- Always-built objects: `cgroup.o`, `rstat.o`, `namespace.o`, `cgroup-v1.o`, `freezer.o`.
- Feature-gated objects are added by `CONFIG_*`: `legacy_freezer.o`, `pids.o`, `rdma.o`, `cpuset.o`, `cpuset-v1.o`, `misc.o`, `dmem.o`, `debug.o`.

Dependencies:
- Controlled entirely by kernel config symbols such as `CONFIG_CGROUP_PIDS`, `CONFIG_CPUSETS`, and `CONFIG_CGROUP_DEBUG`.

Integration role:
- Establishes that `cgroup-v1.c` and `cgroup-internal.h` are part of the core cgroup kernel build, not optional legacy add-ons.
- Reveals the split between unconditional core cgroup pieces and subsystem-specific extensions.

Risks:
- Config combinations determine which controllers and legacy helpers are linked; research on cgroup behavior must account for compile-time presence.
- `cpuset-v1.o` being separate from `cpuset.o` indicates version-specific logic can diverge at build time.

Study notes:
- This file is useful for scoping the cgroup subsystem surface and spotting which controllers have dedicated source files in this directory.

## `sources/bpf-next/kernel/cgroup/cgroup-internal.h`
Purpose: internal cgroup core header defining shared structs, helper macros, iteration patterns, and cross-file function declarations for the cgroup implementation.

Important symbols/configuration:
- `TRACE_CGROUP_PATH(...)` caches `cgroup_path()` into a shared buffer under `trace_cgroup_path_lock` before firing tracepoints; this avoids hidden lock nesting inside trace handlers.
- `struct cgroup_fs_context` is the mount/reconfigure context, including v1-specific fields like `subsys_mask`, `name`, `release_agent`, `none`, and `cpuset_clone_children`.
- `struct cgroup_file_ctx` stores per-open-file state for PSI, proc/task iteration, pidlist tracking, and peak accounting.
- `struct cgrp_cset_link` models the many-to-many relation between `struct cgroup` and `struct css_set`.
- `struct cgroup_taskset` and `struct cgroup_mgctx` capture migration-time cset/task state and preloaded destination/source sets.
- Macros: `for_each_root`, `for_each_subsys`, `CGROUP_TASKSET_INIT`, `CGROUP_MGCTX_INIT`, `DEFINE_CGROUP_MGCTX`.

Dependencies:
- Pulls in public cgroup APIs plus kernfs, workqueue, refcount, list, and fs-parameter parsing headers.
- Assumes external globals such as `cgroup_subsys[]`, `cgroup_roots`, `css_set_lock`, and `cgroup_mutex`.

Integration role:
- Shared contract between `cgroup.o`, `cgroup-v1.c`, `namespace.c`, `rstat.c`, and controller code.
- Exposes internal lifecycle operations: root setup, subtree attach/migration, proc-file write helpers, root lookup, and v1 mount parsing.

Risks:
- Several helpers rely on specific locking contracts (`lockdep_assert_held`, `__acquires`, `__releases`, RCU-safe iteration); misuse will create subtle lifetime bugs.
- `put_css_set()` has a lockless fast path and locked zero-ref path; callers must respect the implied publication/lifetime rules.
- Shared trace path buffer is global and serialized by spinlock, so trace paths are safe but not reentrant without that contract.

Study notes:
- This header is the best map of internal cgroup architecture in this subset: mount context, membership graph, migration state, and file-operation context all appear here.
- The v1-specific declarations at the end clearly separate legacy hierarchy entry points from generic cgroup core.

## `sources/bpf-next/kernel/cgroup/cgroup-v1.c`
Purpose: legacy cgroup v1 hierarchy implementation: mount/remount parsing, v1 core files, task migration helpers, pidlist caching for `tasks`/`cgroup.procs`, release-agent support, proc stats, and boot-parameter handling.

Important symbols/configuration:
- Boot/runtime toggles:
  - `cgroup_no_v1_mask`, `cgroup_no_v1_named` from `__setup("cgroup_no_v1=", ...)`.
  - `proc_show_all` from `__setup("cgroup_v1_proc=", ...)`.
  - `CGROUP_PIDLIST_DESTROY_DELAY` controls delayed pidlist cache destruction.
- Migration helpers:
  - `cgroup_attach_task_all()` mirrors one task’s cgroup placement across all roots.
  - `cgroup_transfer_tasks()` migrates all tasks from one v1 cgroup to another using `DEFINE_CGROUP_MGCTX`.
- PID list cache:
  - `struct cgroup_pidlist` stores namespace-specific cached sorted PID/TGID arrays.
  - `cgroup_pidlist_find_create()`, `pidlist_array_load()`, and seq_file ops implement shared cached reads for `tasks` and `cgroup.procs`.
- File interface:
  - `cgroup1_base_files[]` defines v1 control files and hooks.
  - `__cgroup1_procs_write()` enforces attach permissions using file-open creds and target task creds.
  - `cgroup_release_agent_write/show()`, `notify_on_release` read/write, and `clone_children` read/write expose legacy root/cgroup knobs.
- Mount/remount:
  - `cgroup1_fs_parameters[]`, `cgroup1_parse_param()`, `check_cgroupfs_options()`, `cgroup1_root_to_use()`, `cgroup1_get_tree()`, `cgroup1_reconfigure()`.
  - `cgroup1_kf_syscall_ops` wires legacy rename/show/mkdir/rmdir/show_path behavior into kernfs.
- Other exported/visible functionality:
  - `proc_cgroupstats_show()` renders `/proc/cgroups`.
  - `cgroupstats_build()` fills task state counters for userspace.
  - `cgroup1_check_for_release()` and `cgroup1_release_agent()` implement userspace release notifications.
  - `task_get_cgroup1()` looks up a task’s cgroup by v1 hierarchy ID.

Dependencies:
- Depends heavily on cgroup core helpers from `cgroup-internal.h`, kernfs, seq_file, workqueues, task iteration, namespace APIs, mount/fs parsing, and userspace helper execution.
- Trace integration uses `trace/events/cgroup.h` and the `TRACE_CGROUP_PATH` helper.
- Permission checks depend on capability helpers from `kernel/capability.c` via `file_ns_capable()` and `capable()`.

Integration role:
- Supplies the full legacy-hierarchy behavior behind cgroup v1 mounts and procfs visibility.
- Connects user-facing v1 file operations to core cgroup migration, reference, and root-management logic.
- Acts as the compatibility layer beside the default v2 hierarchy (`cgrp_dfl_root`).

Risks:
- PID list caching is a performance workaround with intentionally stale windows; reads are sorted and stable per snapshot, not globally live.
- `cgroup_pidlist_start()` returns `ERR_PTR(ret)` while holding `pidlist_mutex`; correctness depends on seq_file stop/unwind behavior and is worth checking alongside callers.
- Release agent execution launches userspace helper asynchronously and races intentionally with later cgroup repopulation or child creation.
- Remount behavior is deprecated for option changes and tightly constrained; mismatched flags/names or populated hierarchies fail.
- Mount option parsing mixes legacy controller names, `all`, `none`, `name=`, and cpuset-specific `noprefix`, so invalid combinations are easy to hit.

Study notes:
- The pidlist machinery explains why v1 `tasks` and `cgroup.procs` are more complex than simple iterators: ordering guarantees are namespace-relative and shared across readers.
- `cgroup1_root_to_use()` is the key mount selection routine: it either reuses an existing matching hierarchy or creates a new one, but only in the initial cgroup namespace.
- Many paths explicitly exclude `cgrp_dfl_root`, showing where v1 and v2 diverge operationally.
