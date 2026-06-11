## `sources/bpf-next/drivers/android/binder/thread.rs`
- **Purpose:** Rust-side binder thread model. Owns per-thread looper state, local work queue, transaction stack participation, binder `write/read/poll` handling, and transaction payload translation/copy.
- **Important symbols/config:** `Thread`, `InnerThread`, `PushWorkRes`, looper flags (`LOOPER_*`), scatter-gather helpers (`ScatterGatherState`, `ScatterGatherEntry`, `PointerFixupEntry`, `UnusedBufferSpace`), `ThreadError`.
- **Dependencies:** Deeply coupled to `Process`, `Transaction`, allocation types (`Allocation`, `AllocationView`, `NewAllocation`), kernel sync/list/uaccess primitives, LSM binder hooks, and trace helpers.
- **Integration role:** This is the main per-thread binder driver execution path. `write()` parses BC_* commands, `read()` emits BR_* work, `copy_transaction_data()` translates embedded binder/fd/buffer objects into a target-process allocation, and `push_work`/`get_work*` bridge thread-local and process-global queues.
- **Risks:** Most correctness risk is in scatter-gather parent fixup validation and object translation; malformed offsets, overflow, or stale ancestor tracking would corrupt target buffers. Concurrency is subtle around `current_transaction`, `looper_need_return`, dead-thread handling, and reuse of singleton `ThreadError` work items.
- **Study notes:** Read in this order: `write_read()` -> `write()/read()` -> `transaction*()` -> `copy_transaction_data()` -> `translate_object()`/`apply_sg()`. The exported names `rust_binder_waitlcl` and `rust_binder_wait` are ABI/debugging relevant.

## `sources/bpf-next/drivers/android/binder/trace.rs`
- **Purpose:** Thin Rust wrappers over binder tracepoints declared via `declare_trace!`.
- **Important symbols/config:** Trace wrappers like `trace_ioctl`, `trace_transaction`, `trace_transaction_fd_send`, `trace_command`, `trace_return`; `raw_transaction()` casts `&Transaction` to the C tracepoint payload type.
- **Dependencies:** `kernel::tracepoint`, kernel C bindings (`rust_binder_transaction`, `task_struct`), `Task`, and the Rust `Transaction` type.
- **Integration role:** Centralizes Rust-to-tracepoint calls used by thread/transaction code so tracing stays type-safe-ish at the Rust boundary.
- **Risks:** Pointer casts rely on the `Transaction` object remaining valid for the call; `to_errno()` collapses `Result` into an integer trace payload, so only errno-level failure detail is preserved.
- **Study notes:** Compare these wrappers directly against `binder_trace.h` to understand the mixed Rust/C tracing ABI.

## `sources/bpf-next/drivers/android/binder/transaction.rs`
- **Purpose:** Rust representation of a binder transaction as a deliverable work item, plus submission, reply construction, fd translation prep, and on-delivery userspace marshaling.
- **Important symbols/config:** `TransactionInfo`, `TRANSACTION_LAYOUT` (`rb_transaction_layout` offsets ABI), `Transaction`, `new()`, `new_reply()`, `submit()`, `can_replace()`, `prepare_file_list()`, `DeliverToRead` impl.
- **Dependencies:** `Thread`, `Process`, `Node/NodeRef`, allocation/fd translation code, binder defs/errors, kernel time/sync primitives.
- **Integration role:** Sits between thread command parsing and destination delivery. It owns the copied target allocation, tracks reply stack ancestry via `from_parent`, and emits `BR_TRANSACTION`, `BR_TRANSACTION_SEC_CTX`, or `BR_REPLY`.
- **Risks:** Outstanding transaction accounting (`is_outstanding`) must stay balanced across normal delivery, cancellation, and drop paths. Reply/unreply transitions and process freeze behavior are easy regression points.
- **Study notes:** `submit()` shows routing policy: oneway goes via node/process async queues; synchronous calls may target an existing thread in the transaction stack. `do_work()` is the userspace ABI writeout point.

## `sources/bpf-next/drivers/android/binder_alloc.c`
- **Purpose:** C binder allocator for per-process mapped transaction buffers, including free/allocated rbtrees, page installation, LRU-based reclaim, async-space accounting, and buffer copy helpers.
- **Important symbols/config:** `binder_alloc_new_buf*`, `sanitized_size()`, `binder_install_buffer_pages()`, `binder_free_buf_locked()`, `binder_alloc_mmap_handler()`, shrinker callbacks, `binder_alloc_copy_*`, debug mask flags.
- **Dependencies:** Linux mm/vma/page APIs, rbtrees/lists/LRU, binder tracepoints, `binder_alloc.h` types.
- **Integration role:** Backend memory manager used by binder processes for transaction payload storage. Rust `copy_transaction_data()` conceptually feeds into the same allocator model on the C side.
- **Risks:** Page lifecycle is highly concurrent: mapped flag ordering uses acquire/release barriers, reclaim races with VMA teardown, and free-buffer coalescing must preserve page-LRU correctness. `sanitized_size()` is the main overflow/size hardening point.
- **Study notes:** Core flow is `binder_alloc_mmap_handler()` -> `binder_alloc_new_buf()` -> page install -> user/kernel copies -> `binder_alloc_free_buf()` -> shrinker reclaim. The async spam detector is allocator-side policy, not thread-side.

## `sources/bpf-next/drivers/android/binder_alloc.h`
- **Purpose:** Public allocator data model and API for binder buffer management.
- **Important symbols/config:** `struct binder_buffer`, `struct binder_shrinker_mdata`, `struct binder_alloc`, exported allocator/copy APIs, KUnit-only helpers.
- **Dependencies:** Linux MM/list/rbtree/list_lru APIs and UAPI binder definitions.
- **Integration role:** Defines the allocator contract used by binder core, tests, and shrinker logic.
- **Risks:** Several struct fields encode state machines through bitfields (`free`, `allow_user_free`, `async_transaction`, `oneway_spam_suspect`); misuse across call sites can break reclaim or expose unsafe buffer access.
- **Study notes:** Field comments are unusually valuable here; they document invariants better than many call sites.

## `sources/bpf-next/drivers/android/binder_internal.h`
- **Purpose:** Internal binder subsystem umbrella header for devices, processes, threads, nodes, refs, transactions, stats, and work items.
- **Important symbols/config:** `binder_device`, `binderfs_info`, `binder_stats`, `binder_work`, `binder_node`, `binder_ref`, `binder_proc`, `binder_thread`, `binder_transaction`, `binder_object`.
- **Dependencies:** Binder allocator/header types, binderfs UAPI, Linux fs/mutex/refcount/types.
- **Integration role:** Defines the C-side object graph and lock/invariant documentation for the binder driver. It is the structural reference for matching Rust replacements/adapters.
- **Risks:** Lock ordering is critical (`outer` -> `node` -> `inner`), and many fields change protection domain depending on lifecycle state. Mixed Rust/C implementations must preserve these invariants.
- **Study notes:** Use this file as the map when correlating Rust `Thread`/`Transaction` with legacy C `binder_thread`/`binder_transaction`.

## `sources/bpf-next/drivers/android/binder_netlink.c`
- **Purpose:** Auto-generated generic-netlink family definition for binder.
- **Important symbols/config:** Empty `binder_nl_ops[]`, multicast group table with `BINDER_NLGRP_REPORT`, `binder_nl_family`.
- **Dependencies:** Generic netlink core and generated UAPI header `binder_netlink.h`.
- **Integration role:** Registers a binder netlink family with multicast support; actual commands are absent in this visible file, so current visible functionality is family/group declaration only.
- **Risks:** Since `split_ops` is empty, any expected command handling must live elsewhere or is not yet implemented. Regeneration is the intended edit path.
- **Study notes:** Treat this as generated ABI scaffolding tied to `Documentation/netlink/specs/binder.yaml`.

## `sources/bpf-next/drivers/android/binder_netlink.h`
- **Purpose:** Generated header exposing binder generic-netlink family declarations.
- **Important symbols/config:** `BINDER_NLGRP_REPORT` enum value and `extern struct genl_family binder_nl_family`.
- **Dependencies:** Netlink/genetlink headers and UAPI binder netlink definitions.
- **Integration role:** Shared declaration point for binder code that needs to register or reference the netlink family.
- **Risks:** Generated file; manual edits would be lost.
- **Study notes:** Minimal by design; pair with `binder_netlink.c` and the YAML spec.

## `sources/bpf-next/drivers/android/binder_trace.h`
- **Purpose:** C tracepoint definitions for binder operations, transactions, buffers, page/LRU activity, commands/returns, and netlink reporting.
- **Important symbols/config:** `TRACE_EVENT`/`DECLARE_EVENT_CLASS` blocks such as `binder_transaction`, `binder_transaction_fd_send/recv`, `binder_update_page_range`, `binder_netlink_report`.
- **Dependencies:** Binder core structs, tracepoint infrastructure, binder command/return string tables from elsewhere.
- **Integration role:** Canonical tracing ABI consumed by both C binder code and Rust wrappers in `trace.rs`.
- **Risks:** Trace payload fields mirror internal structs directly; struct layout or lifetime mistakes elsewhere can make traces misleading. The Rust wrapper signatures must stay aligned with these declarations.
- **Study notes:** Good file for understanding observable subsystem behavior without reading every call path.

## `sources/bpf-next/drivers/android/binderfs.c`
- **Purpose:** Binder filesystem implementation, including mount parsing, binder-control device, dynamic device node creation, feature files, and optional binder logs exposure.
- **Important symbols/config:** `binderfs_binder_device_create()`, `binder_ctl_ioctl()`, `binderfs_fill_super()`, mount options `max` and `stats=global`, feature booleans (`oneway_spam_detection`, `extended_error`, `freeze_notification`, `transaction_report`).
- **Dependencies:** VFS/fs_context APIs, IDA minor allocation, binder core device registration hooks, binder debugfs-style entry table.
- **Integration role:** User/admin-facing provisioning layer for binder devices and binderfs metadata. It wires binder core into a mountable filesystem namespace.
- **Risks:** Minor-number accounting and inode/device lifetime are shared across mount instances; error unwinding in device creation must stay balanced. `stats_mode` remount restrictions are enforced here.
- **Study notes:** Read `binderfs_fill_super()` for the mount-time object model, then `binderfs_binder_device_create()` for runtime device creation semantics.

## `sources/bpf-next/drivers/android/dbitmap.h`
- **Purpose:** Small dynamic bitmap helper used by binder to allocate the smallest available descriptor ID efficiently.
- **Important symbols/config:** `struct dbitmap`, `dbitmap_init/free`, `dbitmap_grow/shrink`, `dbitmap_acquire_next_zero_bit`, `NBITS_MIN`.
- **Dependencies:** Linux bitmap helpers and allocator APIs.
- **Integration role:** Optimizes binder ref descriptor allocation while allowing lock-drop-and-retry resize workflows.
- **Risks:** This API intentionally does not synchronize access; callers must serialize externally. Grow/shrink helpers accept possibly stale preallocated buffers and revalidate before commit.
- **Study notes:** The fallback behavior is notable: failed grow can disable the dbitmap entirely, forcing callers onto slower lookup paths.

## `sources/bpf-next/drivers/android/tests/Makefile`
- **Purpose:** Kbuild entry for binder Android driver tests.
- **Important symbols/config:** `obj-$(CONFIG_ANDROID_BINDER_ALLOC_KUNIT_TEST) += binder_alloc_kunit.o`.
- **Dependencies:** Kconfig symbol `CONFIG_ANDROID_BINDER_ALLOC_KUNIT_TEST`.
- **Integration role:** Conditionally includes the binder allocator KUnit suite in test builds.
- **Risks:** None in logic; build inclusion depends entirely on the config symbol.
- **Study notes:** This confirms the visible test scope is allocator-focused only.

## `sources/bpf-next/drivers/android/tests/binder_alloc_kunit.c`
- **Purpose:** Exhaustive KUnit coverage for binder allocator page allocation/free/LRU behavior across many buffer alignment and free-order combinations.
- **Important symbols/config:** `BUFFER_NUM`, `TOTAL_EXHAUSTIVE_CASES`, `enum buf_end_align_type`, helpers `binder_alloc_test_alloc_free()`, `permute_frees()`, `gen_buf_offsets()`, suite `binder_alloc_test_suite`.
- **Dependencies:** KUnit, anon inode + mmap test harness, allocator internals from `binder_alloc.h`/`binder_internal.h`, exported KUnit-visible symbols.
- **Integration role:** Validates allocator correctness, especially page sharing and LRU transitions, by driving a near-real mmap-backed binder_alloc instance.
- **Risks:** Test is combinatorially large and marked slow. It focuses on allocator/page-state invariants, not broader binder transaction semantics.
- **Study notes:** The most interesting part is the generated alignment matrix plus all free permutations; it documents expected allocator behavior better than prose comments elsewhere.

## `sources/bpf-next/drivers/ata/Kconfig`
- **Purpose:** Kconfig menu for libata and ATA/SATA/PATA drivers, feature toggles, and dependency wiring.
- **Important symbols/config:** Top-level `ATA`, shared knobs like `ATA_VERBOSE_ERROR`, `ATA_FORCE`, `ATA_ACPI`, `SATA_PMP`, `ATA_SFF`, and many controller-specific `CONFIG_*` entries including `SATA_ACARD_AHCI`.
- **Dependencies:** Broad kernel config dependencies (`PCI`, `HAS_DMA`, `ACPI`, architecture symbols, etc.).
- **Integration role:** Governs which ATA core pieces and controller drivers are built, including the ACard AHCI driver visible below.
- **Risks:** Dependency chains are dense; selecting one symbol can implicitly pull common core pieces (`SATA_HOST`, `PATA_TIMINGS`, `SCSI`). Build/review work should verify the exact config path for the target driver.
- **Study notes:** For the visible driver, the relevant entry is `SATA_ACARD_AHCI`, which selects `SATA_HOST`.

## `sources/bpf-next/drivers/ata/Makefile`
- **Purpose:** Kbuild object map for libata core and controller-specific drivers.
- **Important symbols/config:** `obj-$(CONFIG_SATA_ACARD_AHCI) += acard-ahci.o libahci.o`; `libata-y` composition and feature-conditioned additions.
- **Dependencies:** Kconfig symbols from `drivers/ata/Kconfig`.
- **Integration role:** Connects config selections to actual objects and shows that `acard-ahci` is layered on top of shared AHCI/libata objects rather than standalone.
- **Risks:** Ordering comments matter for some legacy drivers; shared-object linkage means behavior changes in `libahci`/`libata` can affect `acard-ahci` indirectly.
- **Study notes:** This file is the quickest way to see that `acard-ahci` depends on common AHCI infrastructure.

## `sources/bpf-next/drivers/ata/acard-ahci.c`
- **Purpose:** PCI libata driver for the ACard ATP8620 AHCI variant.
- **Important symbols/config:** `acard_ops`, `acard_ahci_qc_prep()`, `acard_ahci_qc_fill_rtf()`, `acard_ahci_port_start()`, `acard_ahci_init_one()`, PCI ID table `{ ARTOP, 0x000d }`.
- **Dependencies:** libata, shared AHCI helpers (`ahci.h`), PCI/PM/DMA/scsi subsystems.
- **Integration role:** Specializes generic AHCI behavior for ACard quirks: no NCQ (`AHCI_HFLAG_NO_NCQ`), custom received-FIS sizing, custom SG/EOT handling, and tailored suspend/resume flow.
- **Risks:** Hardware-specific SG setup is the main quirk surface: `acard_ahci_fill_sg()` must set EOT and respect segment limits. Resume path depends on AHCI controller reset/init sequencing and BIOS/PM flags.
- **Study notes:** Read `acard_ahci_qc_prep()` and `acard_ahci_port_start()` first; they show nearly all device-specific divergence from stock AHCI behavior.
