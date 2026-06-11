## `sources/bpf-next/init/initramfs.c`
- Purpose: kernel early-boot initramfs/initrd loader. It parses `newc`/`crc` cpio archives, optionally decompresses them, creates files/dirs/devnodes/symlinks in rootfs, and manages built-in initramfs plus external initrd lifetime.
- Important symbols: `unpack_to_rootfs()`, FSM states (`Start`..`Reset`), `parse_header()`, `do_name()/do_copy()/do_symlink()`, hardlink table via `find_link()/free_hash()`, checksum tracking via `csum_present/io_csum`, async boot integration via `populate_rootfs()` and `wait_for_initramfs()`.
- Dependencies/integration: uses kernel decompressor dispatch (`decompress_method`), init-time VFS/syscall wrappers (`init_mkdir`, `init_link`, `init_unlink`, `filp_open`, `vfs_*`), memblock/initrd globals, async initcalls, security hook `security_initramfs_populated()`, and optional sysfs exposure of retained initrd.
- Risks/study notes: strong input validation around `name_len`, NUL-terminated names, and checksum mismatch; notable edge handling for archives lacking `TRAILER!!!`, oversized names, hardlinks, preserved mtimes, crashkernel overlap, and mixed compressed/uncompressed segments.

## `sources/bpf-next/init/initramfs_internal.h`
- Purpose: tiny internal interface for initramfs code/tests.
- Important symbols: declares `unpack_to_rootfs()` and fixes `CPIO_HDRLEN` at `110`, the ASCII `newc` header size used by parser and tests.
- Integration: shared by `initramfs.c` and its KUnit suite; not an external API.

## `sources/bpf-next/init/initramfs_test.c`
- Purpose: KUnit coverage for `unpack_to_rootfs()` behavior using synthetic cpio images assembled in-memory.
- Important symbols: `struct initramfs_test_cpio`, `fill_cpio()`, tests for extraction, missing NUL in filename, file data, CRC handling, hardlinks without trailer, large entry counts, padded filenames, and `PATH_MAX` boundary handling.
- Dependencies/integration: uses `init_*` syscalls, `filp_open/kernel_read`, KUnit assertions, and `CONFIG_INITRAMFS_PRESERVE_MTIME` conditionals to verify timestamp semantics.
- Risks/study notes: tests document security-sensitive cases directly in comments, especially filename overrun prevention and leak handling for hardlink state.

## `sources/bpf-next/init/main.c`
- Purpose: central kernel boot path from `start_kernel()` through initcall execution and spawning PID 1. It owns command-line parsing, initrd/bootconfig consumption, subsystem bring-up ordering, and final handoff to userspace init.
- Important symbols: `start_kernel()`, `rest_init()`, `kernel_init()/kernel_init_freeable()`, command-line handlers (`early_param`, `__setup`), initcall execution (`do_one_initcall`, `do_initcalls`), bootconfig helpers, and init process selection (`run_init_process`, `/init`, `/sbin/init`, etc.).
- Dependencies/integration: ties together architecture hooks, memblock, async init, initramfs wait (`wait_for_initramfs()`), KUnit (`kunit_run_all_tests()`), integrity key loading, and strict RWX finalization.
- Risks/study notes: ordering is the main invariant; many branches are config-gated (`CONFIG_BOOT_CONFIG`, `CONFIG_BLK_DEV_INITRD`, tracing, randomize-kstack, strict RWX). Unknown boot options are intentionally forwarded to userspace unless filtered by specific heuristics.

## `sources/bpf-next/init/noinitramfs.c`
- Purpose: fallback rootfs population path when no initramfs is used.
- Important symbols: `default_rootfs()` creates minimal `/dev`, `/dev/console`, and `/root`, then enables usermode helpers; registered with `rootfs_initcall`.
- Integration: complements `initramfs.c`; provides just enough filesystem state for early init to run.
- Risks/study notes: intentionally tiny; failure only logs a warning and returns the initcall error.

## `sources/bpf-next/init/version-timestamp.c`
- Purpose: materializes build-time UTS metadata and the fixed `linux_banner`.
- Important symbols: concrete `init_uts_ns` initializer and `linux_banner[]` string composed from generated compile/release headers.
- Integration: included by `version.c` to provide the final non-weak definitions generated late in the build.

## `sources/bpf-next/init/version.c`
- Purpose: wraps version/build identity exports and early hostname parsing.
- Important symbols: `early_hostname()` updates `init_uts_ns.name.nodename`, `linux_proc_banner[]`, `BUILD_SALT`, `BUILD_LTO_INFO`, weak declarations for `init_uts_ns` and `linux_banner`, then `#include "version-timestamp.c"` to override them.
- Integration: exports `init_uts_ns` and binds generated build metadata into the init subsystem.
- Risks/study notes: the weak-then-include pattern is build-system-sensitive and intentionally unusual; the comment explains it is required because version/timestamp finalize very late.

## `sources/bpf-next/io_uring/Kconfig`
- Purpose: config switches for optional io_uring subfeatures.
- Important symbols/config: `IO_URING_ZCRX`, `IO_URING_BPF`, and `IO_URING_BPF_OPS`, each `def_bool y` but gated by feature dependencies like `PAGE_POOL`, `INET`, `NET_RX_BUSY_POLL`, `BPF_JIT`, and `DEBUG_INFO_BTF`.
- Integration: controls whether corresponding compilation units from `io_uring/Makefile` are built and whether related APIs in headers are live.

## `sources/bpf-next/io_uring/Makefile`
- Purpose: build manifest for io_uring objects.
- Important symbols/config: `obj-$(CONFIG_IO_URING)` main object list, plus conditional objects for `ZCRX`, `IO_WQ`, `FUTEX`, `EPOLL`, `NET`, `PROC_FS`, `IO_URING_BPF`, and `IO_URING_BPF_OPS`; optional `GCOV_PROFILE`.
- Integration: maps Kconfig feature bits to implementation files. Notable detail: `openclose.o` appears twice in the main list, worth checking whether intentional or benign duplication in kbuild expansion.

## `sources/bpf-next/io_uring/advise.c`
- Purpose: io_uring handlers for `madvise` and `fadvise`.
- Important symbols: prep/issue pairs `io_madvise_prep()/io_madvise()` and `io_fadvise_prep()/io_fadvise()`, request-private structs `io_madvise` and `io_fadvise`, and `io_fadvise_force_async()` policy.
- Dependencies/integration: decodes fields from `io_uring_sqe`, uses `do_madvise()` or `vfs_fadvise()`, sets `REQ_F_FORCE_ASYNC` where blocking behavior is possible, and returns `IOU_COMPLETE`.
- Risks/study notes: multiple SQE fields are repurposed (`off`, `addr`, `len`, `fadvise_advice`); config gates return `-EOPNOTSUPP` when syscalls/MMU support is absent.

## `sources/bpf-next/io_uring/advise.h`
- Purpose: declarations for the advise opcode handlers.
- Integration: consumed by core opcode definition/dispatch code; no feature guards here, so callers rely on `.c` runtime `#if` behavior.

## `sources/bpf-next/io_uring/alloc_cache.c`
- Purpose: generic small-object allocation cache for io_uring internals.
- Important symbols: `io_alloc_cache_init()`, `io_alloc_cache_free()`, `io_cache_alloc_new()`.
- Dependencies/integration: uses `kvmalloc_array`, `kmalloc`, `kvfree`; paired with inline fast-path helpers in `alloc_cache.h`.
- Risks/study notes: `io_alloc_cache_init()` returns `false` on success and `true` on failure, which is counterintuitive and easy to misuse.

## `sources/bpf-next/io_uring/alloc_cache.h`
- Purpose: inline API for push/pop allocation caching with KASAN-aware poisoning.
- Important symbols: `IO_ALLOC_CACHE_MAX`, `io_alloc_cache_put/get`, `io_cache_alloc`, `io_cache_free`.
- Dependencies/integration: depends on `struct io_alloc_cache` from `linux/io_uring_types.h` and KASAN mempool helpers.
- Risks/study notes: cached objects may be partially zeroed via `init_clear`; under KASAN, unpoisoning and explicit clearing are required on reuse.

## `sources/bpf-next/io_uring/bpf-ops.c`
- Purpose: registers io_uring BPF struct-ops support and BPF-callable kfuncs.
- Important symbols: kfuncs `bpf_io_uring_submit_sqes()` and `bpf_io_uring_get_region()`, verifier hooks `bpf_io_is_valid_access()` / `bpf_io_btf_struct_access()`, struct-ops lifecycle `bpf_io_reg()/bpf_io_unreg()`, and `io_unregister_bpf_ops()`.
- Dependencies/integration: depends on BTF, BPF verifier/struct_ops infrastructure, io_uring ring internals (`io_submit_sqes`, mapped regions, loop params), and module init via `__initcall(io_uring_bpf_init)`.
- Risks/study notes: installation is limited to rings with `IORING_SETUP_DEFER_TASKRUN` and without SQPOLL/IOPOLL; locking uses both global `io_bpf_ctrl_mutex` and per-ring `uring_lock`.

## `sources/bpf-next/io_uring/bpf-ops.h`
- Purpose: shared definitions for io_uring BPF struct-ops.
- Important symbols: region IDs (`IOU_REGION_MEM/CQ/SQ`), `struct io_uring_bpf_ops`, and `io_unregister_bpf_ops()` feature-gated stub.
- Integration: consumed by BPF ops implementation and ring teardown paths.

## `sources/bpf-next/io_uring/bpf_filter.c`
- Purpose: classic-BPF-based SQE filtering for io_uring restrictions.
- Important symbols: `struct io_bpf_filter`, sentinel `dummy_filter`, `__io_uring_run_bpf_filters()`, filter-set refcount/COW management, `io_uring_check_cbpf_filter()` validator, and `io_register_bpf_filter()`.
- Dependencies/integration: uses RCU, refcounting, socket-BPF program creation, opcode metadata (`io_issue_defs`), and `io_restriction` ownership semantics.
- Risks/study notes: filter chains are append-front; deny-all for unspecified opcodes is encoded by installing `dummy_filter`. The filter validator rewrites `BPF_ABS`/`BPF_LEN` loads into context-safe forms and rejects unsupported instructions.

## `sources/bpf-next/io_uring/bpf_filter.h`
- Purpose: public-internal interface for BPF filter registration/execution.
- Important symbols: `io_register_bpf_filter`, `io_put_bpf_filters`, `io_bpf_filter_clone`, and inline `io_uring_run_bpf_filters()`.
- Integration: compiled behavior depends on `CONFIG_IO_URING_BPF`; stubs either reject registration or no-op.

## `sources/bpf-next/io_uring/cancel.c`
- Purpose: async/sync cancellation engine for io_uring requests across io-wq, poll, timeouts, waitid, futex, deferred work, and ring teardown.
- Important symbols: `io_cancel_req_match()`, `io_async_cancel_prep()/io_async_cancel()`, `io_sync_cancel()`, `io_try_cancel()`, `io_cancel_remove[_all]()`, `io_uring_cancel_generic()`, and helpers for linked-request safety.
- Dependencies/integration: touches many subsystems (`io_wq`, poll, timeout, waitid, futex, SQPOLL, per-task tctx tracking, linked requests, task work).
- Risks/study notes: matching semantics depend on flag combinations (`FD`, `ANY`, `USERDATA`, `OP`, `ALL`) and per-cancel sequence numbers to avoid double-matching; cancellation paths intentionally distinguish pending vs running work.

## `sources/bpf-next/io_uring/cancel.h`
- Purpose: cancellation data structure and shared declarations.
- Important symbols: `struct io_cancel_data`, prototypes for sync/async cancellation helpers, and inline `io_cancel_match_sequence()`.
- Integration: used broadly by poll/timeout/futex/waitid and teardown code to standardize match semantics.

## `sources/bpf-next/io_uring/cmd_net.c`
- Purpose: io_uring command dispatcher for socket-specific uring commands.
- Important symbols: support for `SIOCINQ`, `SIOCOUTQ`, `GETSOCKOPT`, `SETSOCKOPT`, TX timestamp multishot delivery, and `GETSOCKNAME` through `io_uring_cmd_sock()`.
- Dependencies/integration: operates on `struct socket` from `cmd->file->private_data`, uses socket-layer helpers (`do_sock_*`, `do_getsockname`, `skb_get_tx_timestamp`), and posts 32-byte CQEs for timestamp events.
- Risks/study notes: TX timestamp path requires `IO_URING_F_CQE32`, drains `sk_error_queue`, and encodes timestamp metadata into CQE flags plus a packed `io_timespec`.

## `sources/bpf-next/io_uring/epoll.c`
- Purpose: io_uring wrappers for `epoll_ctl` and event delivery from an epoll file.
- Important symbols: `io_epoll_ctl_prep()/io_epoll_ctl()` and `io_epoll_wait_prep()/io_epoll_wait()`.
- Dependencies/integration: uses `do_epoll_ctl()` and `epoll_sendevents()`, with nonblocking retry behavior mapped to `-EAGAIN`.
- Risks/study notes: `epoll_wait` here is not a sleeping wait syscall equivalent; it just drains ready events from `req->file` and asks the core to retry later when zero were available.

## `sources/bpf-next/io_uring/epoll.h`
- Purpose: declarations for epoll opcode handlers.
- Integration: only exposed when `CONFIG_EPOLL` is set.

## `sources/bpf-next/io_uring/eventfd.c`
- Purpose: eventfd notification support for io_uring completion queues.
- Important symbols: `struct io_ev_fd`, `io_eventfd_register()`, `io_eventfd_unregister()`, `io_eventfd_signal()`, RCU-delayed signal fallback helpers.
- Dependencies/integration: tied to `ctx->io_ev_fd`, `ctx->rings_rcu`, CQ tail tracking, and eventfd/epoll wake masks.
- Risks/study notes: signaling is RCU/refcount protected and tries to preserve user expectation that CQ eventfd counts only advance when new CQEs appear; async-worker-only notification is controlled by `eventfd_async`.

## `sources/bpf-next/io_uring/eventfd.h`
- Purpose: eventfd registration/signaling declarations.
- Integration: used by ring setup/teardown and completion posting code.

## `sources/bpf-next/io_uring/fdinfo.c`
- Purpose: `/proc/.../fdinfo` renderer for io_uring rings.
- Important symbols: `io_uring_show_fdinfo()`, internal dump of SQ/CQ heads/tails, SQEs/CQEs, SQPOLL thread stats, fixed files/buffers, poll list, CQ overflow list, and optional NAPI state.
- Dependencies/integration: relies on ring shared memory layout, opcode metadata (`io_uring_get_opcode`, `io_issue_defs`), cancel table, file/buffer tables, and proc seq_file APIs.
- Risks/study notes: output can be imprecise on active rings because some fields are sampled locklessly; uses `mutex_trylock()` specifically to avoid seq-lock/uring-lock deadlock.

## `sources/bpf-next/io_uring/fdinfo.h`
- Purpose: declaration for fdinfo dumping.
- Integration: wired into procfs file operations elsewhere.

## `sources/bpf-next/io_uring/filetable.c`
- Purpose: fixed-file table allocation and slot management for io_uring.
- Important symbols: `io_alloc_file_tables()`, `io_free_file_tables()`, `__io_fixed_fd_install()/io_fixed_fd_install()`, `io_fixed_fd_remove()`, `io_register_file_alloc_range()`, and bitmap allocator `io_file_bitmap_get()`.
- Dependencies/integration: works with resource-node abstraction (`io_rsrc_node_*`), ring submit lock, per-ring file allocation ranges, and fixed-file registration syscalls.
- Risks/study notes: rejects installing io_uring files into fixed-file slots, uses a bitmap plus `alloc_hint`, and special-cases `IORING_FILE_INDEX_ALLOC` for automatic slot selection.

## `sources/bpf-next/io_uring/filetable.h`
- Purpose: file-table declarations plus inline metadata packing helpers.
- Important symbols: bitmap set/clear helpers, slot flag encoding masks (`FFS_*`), `io_slot_file()`, `io_fixed_file_set()`, and `io_file_table_set_alloc_range()`.
- Integration: packs small file capability flags into low bits of `node->file_ptr`, so callers must use helpers instead of raw pointer access.
- Risks/study notes: low-bit pointer tagging assumes alignment; the helpers encode `REQ_F_SUPPORT_NOWAIT`-related state into the fixed-file slot.

## `sources/bpf-next/io_uring/fs.c`
- Purpose: io_uring implementations for path-based filesystem ops: rename, unlink/rmdir, mkdir, symlink, and hard link.
- Important symbols: request-private structs for each op, prep/issue/cleanup triplets such as `io_renameat_prep()/io_renameat()/io_renameat_cleanup()`, and delayed filename acquisition via `delayed_getname*`.
- Dependencies/integration: uses VFS helper wrappers from `../fs/internal.h`, requires async execution (`REQ_F_FORCE_ASYNC`), and cleanup flags (`REQ_F_NEED_CLEANUP`) because filenames are held across preparation/issue boundaries.
- Risks/study notes: fixed-file mode is rejected for these path ops; prep carefully unwinds partially acquired filenames on error.

## `sources/bpf-next/io_uring/fs.h`
- Purpose: declarations for path-operation opcode handlers and cleanup hooks.
- Integration: consumed by the opcode dispatch/cleanup tables.

## `sources/bpf-next/io_uring/futex.c`
- Purpose: io_uring support for futex wait, waitv, and wake, plus cancellation and a small-object cache for wait state.
- Important symbols: `io_futex_prep()`, `io_futex_wait()`, `io_futexv_prep()/wait()`, `io_futex_wake()`, cancellation helpers, `struct io_futex_data`, `struct io_futexv_data`, and completion callbacks that turn futex wakeups into task_work completions.
- Dependencies/integration: calls into futex2/futex wait helpers from `../kernel/futex/futex.h`, uses ring submit lock, cancel hash list `ctx->futex_list`, and `alloc_cache`.
- Risks/study notes: wait requests are marked inflight early so task exit cancellation can find them; waitv ownership arbitration via `owned` bit prevents double completion/unqueue races.

## `sources/bpf-next/io_uring/futex.h`
- Purpose: futex opcode declarations and config-gated stubs.
- Integration: when `CONFIG_FUTEX` is off, cancellation/removal/cache helpers become harmless stubs and behavior collapses accordingly.

## `sources/bpf-next/io_uring/io-wq.c`
- Purpose: io_uring’s internal worker-pool implementation for async offload, including bounded/unbounded worker accounting, hashed serialization, cancellation, CPU hotplug, and lifecycle management.
- Important symbols: `struct io_wq`, `struct io_worker`, per-account state `io_wq_acct`, worker main loop `io_wq_worker()`, enqueue/cancel APIs (`io_wq_enqueue`, `io_wq_cancel_cb`), worker creation/retry paths, hash-based work exclusion (`io_wq_hash_work`, `hash_tail`, waitqueue), and init hook `io_wq_init()`.
- Dependencies/integration: integrates with task_work, cpusets, CPU hotplug, per-task `io_uring_task`, linked work chains, cancellation from ring teardown, and worker-sleep/worker-running scheduler hooks.
- Risks/study notes: concurrency is intricate: several locks plus RCU protect worker lists and current work; hashed work items are serialized by bucket and may stall accounts until prior hash holders drain.

## `sources/bpf-next/io_uring/io-wq.h`
- Purpose: internal io-wq API and flag definitions.
- Important symbols: work flags (`IO_WQ_WORK_CANCEL`, `HASHED`, `UNBOUND`, `CONCURRENT`), `enum io_wq_cancel`, `struct io_wq_hash`, creation/teardown APIs, and `io_wq_current_is_worker()`.
- Integration: provides the contract between core io_uring request code and the worker-pool implementation; also exposes scheduler hook entry points behind `CONFIG_IO_WQ`.
