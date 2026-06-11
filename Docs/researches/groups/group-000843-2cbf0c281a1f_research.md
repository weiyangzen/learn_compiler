## `sources/bpf-next/arch/powerpc/platforms/book3s/vas-api.c`
- Purpose: character-device userspace API for VAS coprocessor windows, currently aimed at NX-GZIP. It exposes `open`/`ioctl(VAS_TX_WIN_OPEN)`/`mmap`/`close` flow and mediates paste-address mapping plus fault recovery.
- Important symbols: global singleton `coproc_device`; per-fd `struct coproc_instance`; `get_vas_user_win_ref()` for pinning `pid`/`tgid`/`mm`; `vas_update_csb()` for userspace CSB fault reporting; `coproc_mmap()` and `vas_mmap_fault()` for paste-page mapping/rebinding; `vas_register_coproc_api()` / `vas_unregister_coproc_api()` for platform registration.
- Dependencies/config: relies on `struct vas_user_win_ops` callbacks (`open_win`, `close_win`, `paste_addr`) and PowerPC/VAS ABI types from `<asm/vas.h>` and `<uapi/asm/vas-api.h>`. Uses MM helpers (`kthread_use_mm`, `vmf_insert_pfn`, `remap_pfn_range`) and signal delivery on CSB write failure.
- Integration role: thin arch driver layer between generic file operations and lower-level VAS window management owned by another platform component. It also preserves process/thread identity so asynchronous NX page-fault completion can still target the right task.
- Risks: heavy lifetime coupling between `txwin->task_ref`, `mm`, `pid`, and VMA; fault paths intentionally emulate failed paste by editing pt_regs and only work when the faulting instruction matches `PPC_INST_PASTE`; singleton device design means only one registered coprocessor node instance here.
- Study notes: focus on the two fault channels separately: paste-page VMA faults (`vas_mmap_fault`) versus NX request CSB update failures (`vas_update_csb`). The comments are unusually explicit about migration/lost-credit behavior.

## `sources/bpf-next/arch/powerpc/platforms/cell/Kconfig`
- Purpose: config entrypoint for Cell/B.E. platform support and SPU userspace filesystem support.
- Important symbols: `PPC_CELL`; `SPU_FS` as tristate default `m`; `SPU_BASE` as hidden bool selecting `PPC_COPRO_BASE`.
- Dependencies/config: `SPU_FS` depends on `PPC_CELL` and `COREDUMP`, and selects `SPU_BASE`. `PPC_CELL` selects `PPC_64S_HASH_MMU` on `PPC64`.
- Integration role: ties Cell platform enablement to SPU core support and optionally the `spufs` module.
- Risks: `SPU_FS` availability is coupled to coredump support, which is non-obvious if only looking for runtime SPU features.
- Study notes: read this before the Makefiles; it explains why `spufs` may be modular while `SPU_BASE` is built-in support.

## `sources/bpf-next/arch/powerpc/platforms/cell/Makefile`
- Purpose: build wiring for Cell platform SPU support.
- Important symbols: `obj-$(CONFIG_SPU_BASE)` adds `spu_callbacks.o`, `spu_base.o`, `spu_syscalls.o`, and the `spufs/` subdirectory.
- Dependencies/config: guarded entirely by `CONFIG_SPU_BASE`.
- Integration role: confirms layering: low-level SPU management and syscall glue live outside `spufs`, while the filesystem implementation is a subcomponent.
- Risks: none in logic; main value is showing object inclusion boundaries.
- Study notes: use this as the top-level map for the Cell SPU codepath.

## `sources/bpf-next/arch/powerpc/platforms/cell/spu_base.c`
- Purpose: low-level physical SPU discovery, IRQ handling, sysfs device registration, SLB fault support, shutdown/crash handling, and global SPU list management.
- Important symbols: exported ops pointers `spu_management_ops` and `spu_priv1_ops`; global `cbe_spu_info[MAX_NUMNODES]`; IRQ handlers `spu_irq_class_{0,1,2}`; MM association via `spu_associate_mm()`; SLB helpers `spu_invalidate_slbs()`, `spu_flush_all_slbs()`, `spu_setup_kernel_slbs()`; init path `init_spu_base()`.
- Dependencies/config: depends on arch SPU register helpers (`spu_mfc_*`, interrupt helpers, `copro_calculate_slb`, `hash_page`), syscore shutdown, and optional `CONFIG_KEXEC_CORE` crash capture. Exports several interfaces consumed by `spufs`.
- Integration role: owns physical SPU objects and their sysfs presence, then hands execution callbacks to higher layers. `spufs` scheduling assumes this file has enumerated and initialized all hardware SPUs.
- Risks: mixed locking model is central: `spu_full_list_lock` plus `spu_full_list_mutex`, node-local `list_mutex`, per-SPU `register_lock`; IRQ handlers call callbacks into upper layers after snapshotting hardware state; several codepaths rely on exact saved/active MM semantics and hash fault behavior.
- Study notes: map the lifecycle in order: `init_spu_base()` -> `spu_enumerate_spus(create_spu)` -> IRQ registration -> sysfs device creation -> list insertion. The comments around list locking and MM association matter.

## `sources/bpf-next/arch/powerpc/platforms/cell/spu_callbacks.c`
- Purpose: dispatch SPU-issued syscalls through a restricted PowerPC syscall table.
- Important symbols: `spu_syscall_table[]` built from `<asm/syscall_table_spu.h>` and `spu_sys_callback(struct spu_syscall_block *s)`.
- Dependencies/config: uses `syscall_fn`, PowerPC syscall numbering, and arch syscall table generation macros. The table is intentionally not a full native syscall table.
- Integration role: called from runtime stop handling in `spufs/run.c` when the SPU executes the special callback stop code.
- Risks: no null-entry guard after table lookup; correctness depends on the generated `syscall_table_spu.h` excluding unsupported/unsafe calls. The comments document policy more than the code enforces it.
- Study notes: this is a narrow ABI boundary. Pair it with `spu_process_callback()` in `run.c` and the `spu_syscall_block` format in arch headers.

## `sources/bpf-next/arch/powerpc/platforms/cell/spu_syscalls.c`
- Purpose: kernel syscall stubs and module-registration glue that let userspace create/run SPU contexts through an implementation supplied by `spufs`.
- Important symbols: RCU-protected `spufs_calls`; `SYSCALL_DEFINE4(spu_create)`; `SYSCALL_DEFINE3(spu_run)`; `register_spu_syscalls()` / `unregister_spu_syscalls()`; coredump forwarding helpers.
- Dependencies/config: under `CONFIG_SPU_FS_MODULE`, it pins the owning module with `try_module_get`; otherwise direct pointer access is used. Depends on `struct spufs_calls` ABI from visible headers.
- Integration role: decouples the syscall ABI from filesystem/module linkage. `spufs` registers its callbacks during module init.
- Risks: registration is singleton and unsynchronized except via simple pointer checks/RCU; `BUG_ON` in unregister path assumes owner identity matches.
- Study notes: useful for understanding how the SPU feature stays callable whether `spufs` is built-in or modular.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/Makefile`
- Purpose: build recipe for the `spufs` module and the SPU-side save/restore helper binaries.
- Important symbols: `spufs-y` object list; `spufs-$(CONFIG_COREDUMP)`; custom SPU toolchain vars `SPU_CC`, `SPU_AS`, `SPU_LD`, `SPU_OBJCOPY`; generated headers `spu_save_dump.h` and `spu_restore_dump.h`.
- Dependencies/config: requires an SPU cross-toolchain (`spu-gcc`, `spu-ld`, etc.) to compile `spu_save.c`/`spu_restore.c` and their crt0 files into raw binaries, then hexdumps them into C headers used by switch code.
- Integration role: bridges host-kernel code and embedded SPU microcode for context switching.
- Risks: unusual build dependency chain; failure is likely at build time if the SPU toolchain is absent. Binary generation is ABI-sensitive and not self-describing.
- Study notes: this file explains why `spu_save.c`/`spu_restore.c` are not ordinary kernel code even though they live in the same tree.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/backing_ops.c`
- Purpose: emulated register/channel operations against a saved `spu_state` instead of live hardware.
- Important symbols: mailbox/signal/runcntl helpers such as `spu_backing_mbox_read()`, `spu_backing_wbox_write()`, `spu_backing_runcntl_write()`, `spu_backing_set_mfc_query()`, and exported ops table `spu_backing_ops`.
- Dependencies/config: operates entirely on `ctx->csa` and `struct spu_context`; mirrors the `spu_context_ops` interface from `spufs.h`.
- Integration role: used whenever a context is not currently bound to hardware, allowing many `spufs` files to expose state uniformly in saved and runnable modes.
- Risks: some operations are stubbed or partial, notably `spu_backing_send_mfc_command()` always returns `-EAGAIN`; event/channel counters are manually simulated and can diverge from hardware semantics if used incorrectly.
- Study notes: compare side-by-side with `hw_ops.c`; the symmetry is deliberate and reveals which file operations are supposed to work in both saved and active states.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/context.c`
- Purpose: SPU context object allocation, teardown, refcounting, owner-MM tracking, and saved-state acquisition helpers.
- Important symbols: global `atomic_t nr_spu_contexts`; `alloc_spu_context()`; `destroy_spu_context()`; `spu_forget()`; `spu_unmap_mappings()`; `spu_acquire_saved()` / `spu_release_saved()`.
- Dependencies/config: depends on CSA setup/teardown (`spu_init_csa`, `spu_fini_csa`), scheduler helpers, and gang membership functions.
- Integration role: central object lifecycle for all `spufs` directory instances and scheduler state.
- Risks: ownership of `ctx->owner` mm is subtle; `spu_forget()` open-codes a saved-state acquire/deactivate sequence and assumes correct call timing during inode teardown; mapping invalidation spans several independently opened pseudo-files.
- Study notes: understand `SPU_STATE_SAVED` vs `SPU_STATE_RUNNABLE` here before reading most file operations.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/coredump.c`
- Purpose: contributes SPU-specific ELF notes to process coredumps by iterating open `spufs` context directories.
- Important symbols: `spufs_ctx_note_size()`, `coredump_next_context()`, `spufs_coredump_extra_notes_size()`, `spufs_coredump_extra_notes_write()`, and `spufs_arch_write_note()`.
- Dependencies/config: depends on `spufs_context_fops`, `iterate_fd`, `spufs_coredump_read[]`, and saved-state acquisition.
- Integration role: serializes exposed SPU pseudo-files into ELF `NT_SPU` notes without reopening files from userspace paths.
- Risks: iteration walks current task file descriptors only; note-writing uses fixed stack buffers for formatted names and stringified scalar values; error paths may stop at the first failing context/note.
- Study notes: `spufs_coredump_read[]` in `file.c` defines what becomes dumpable. This file is plumbing around that table.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/fault.c`
- Purpose: bottom-half handling for SPU-generated faults/events after the hardware IRQ path has stashed state into `ctx->csa`.
- Important symbols: `spufs_handle_event()`, `spufs_handle_class0()`, `spufs_handle_class1()`.
- Dependencies/config: uses `force_sig_fault`, `hash_page`, `copro_handle_mm_fault`, `ctx->ops->restart_dma()`, and event bits like `SPE_EVENT_SPE_DATA_STORAGE`.
- Integration role: called from the run loop in `run.c` after wakeup on stop/fault conditions; converts hardware/class events into signals or event-return flags.
- Risks: `spufs_handle_class1()` deliberately drops `ctx->state_mutex` while faulting in memory, then reacquires it and must repair bookkeeping; current task’s `mm` is assumed for fault handling.
- Study notes: distinguish “event-enabled” contexts, which surface events to userspace, from default contexts, which get synchronous signals.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/file.c`
- Purpose: bulk of `spufs` file semantics: pseudo-files for local store, registers, mailboxes, signals, MFC DMA, stats, debug info, coredump readers, and mmap handlers.
- Important symbols: `struct spufs_attr` and its helpers; many `file_operations` instances; `spufs_ps_fault()` as the generic problem-state VMA fault path; MFC helpers `spufs_check_valid_dma()`, `spufs_mfc_read()`, `spufs_mfc_write()`; exported tables `spufs_dir_contents[]`, `spufs_dir_nosched_contents[]`, `spufs_coredump_read[]`.
- Dependencies/config: deeply depends on `spufs.h`, `spu_context_ops`, saved-vs-live context behavior, Linux seq/poll/mmap APIs, and a large set of SPU ABI constants.
- Integration role: this file defines the actual user-visible `spufs` ABI. `inode.c` only instantiates directory entries from the descriptor tables here.
- Risks: very stateful open/close bookkeeping (`i_openers`, `ctx->{local_store,mfc,cntl,...}`); several poll handlers sleep while holding/depending on `state_mutex`; mmap fault paths may drop `mmap_lock`; DMA validation is manual and partial; saved/live mode branches affect cacheability and PFN choice.
- Study notes: start from `spufs_dir_contents[]` to see the surface area, then trace one representative class each: memory file, mailbox file, DMA file, mmap-backed file, seq/stat file.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/gang.c`
- Purpose: reference-counted gang container for grouping contexts and supporting affinity relationships.
- Important symbols: `alloc_spu_gang()`, `destroy_spu_gang()`, `spu_gang_add_ctx()`, `spu_gang_remove_ctx()`.
- Dependencies/config: uses `kref`, mutexes, and list management; actual affinity scheduling logic lives in `sched.c`.
- Integration role: lightweight ownership/list layer used by `inode.c` during gang/context creation and by scheduler affinity handling.
- Risks: `destroy_spu_gang()` only warns on leaked contexts; `spu_gang_remove_ctx()` mutates affinity flags when removing a context, so ordering matters.
- Study notes: this file is simple; pair it with the richer gang/affinity fields in `spufs.h` and the affinity scheduler code in `sched.c`.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/hw_ops.c`
- Purpose: live-hardware implementation of `spu_context_ops` against MMIO registers of an active SPU.
- Important symbols: hardware mailbox/signal/runcntl/MFC helpers such as `spu_hw_mbox_read()`, `spu_hw_wbox_write()`, `spu_hw_send_mfc_command()`, `spu_hw_restart_dma()`, and exported `spu_hw_ops`.
- Dependencies/config: uses `in_be32/out_be32/out_be64`, interrupt mask/stat helpers, `ctx->spu->problem` and `ctx->spu->priv2`.
- Integration role: selected when a context is bound to a physical SPU by the scheduler; file operations call through this table transparently.
- Risks: many helpers require `register_lock` and exact hardware ordering; `spu_hw_send_mfc_command()` infers result from a reread of the class/cmd register and only distinguishes a few status codes; busy-wait stop in `spu_hw_runcntl_stop()`.
- Study notes: compare carefully with `backing_ops.c` to see which behaviors are true hardware access versus saved-state emulation.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/inode.c`
- Purpose: filesystem implementation for mounting `spufs`, creating context/gang directories, populating pseudo-files, and module init/exit.
- Important symbols: inode cache `spufs_inode_cache`; superblock context structs; `spufs_create()` syscall backend; `spufs_mkdir()`/`spufs_fill_dir()`; gang/context open helpers; affinity setup helpers `spufs_assert_affinity()` / `spufs_set_affinity()`; fs init path `spufs_init()`.
- Dependencies/config: depends on `spu_management_ops` existence, scheduler init, syscall registration, OF property `/spu-isolation` loader extraction, and file descriptor plumbing for returned context/gang directory fds.
- Integration role: front door from syscall/API layer into actual `spufs` objects. It converts `spu_create` requests into directories populated from `file.c` descriptor tables.
- Risks: context lifetime is tied to directory lifetime and close path removal (`spufs_dir_close`); affinity validation is nontrivial and reads global node/SPU state; isolated mode depends on firmware-provided loader blob; some code uses raw `alive` counters for gang liveness.
- Study notes: the most useful path is `spufs_create()` -> `spufs_create_context()`/`spufs_create_gang()` -> `spufs_mkdir()` -> `spufs_fill_dir()`.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/lscsa_alloc.c`
- Purpose: allocate/free the local-store context save area backing `struct spu_state`.
- Important symbols: `spu_alloc_lscsa()` and `spu_free_lscsa()`.
- Dependencies/config: uses `vzalloc`/`vfree` and marks each LS page reserved with `SetPageReserved` / `ClearPageReserved` to permit user mappings.
- Integration role: low-level memory provisioning used by CSA initialization and therefore by every SPU context.
- Risks: explicit page-reserved manipulation is fragile and architecture-sensitive; failure leaves no partial cleanup path because allocation is all-or-nothing.
- Study notes: small file, but important for understanding why local-store mmap can be backed from vmalloc memory in saved state.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/run.c`
- Purpose: main SPU execution loop for `spu_run`, including stop/wakeup processing, isolated-mode setup, SPU syscall callback emulation, event/fault handling, and return-status translation.
- Important symbols: `spufs_stop_callback()`; `spu_stopped()`; `spu_setup_isolated()`; `spu_run_init()` / `spu_run_fini()`; `spu_process_callback()`; `spufs_run_spu()`.
- Dependencies/config: depends on scheduler activation/deactivation, `isolated_loader` from `inode.c`, syscall callback dispatch via `spu_sys_callback()`, and class fault handlers from `fault.c`.
- Integration role: implements the behavior behind `spu_run` syscall once a context exists.
- Risks: intricate restart semantics (`ERESTART*` handling for SPU-originated syscalls); isolated-mode loader path temporarily switches the SPU to kernel mode and purges DMA queue; multiple wait/reacquire cycles across signals and stop events make lock/order correctness critical.
- Study notes: read as a state machine. The 0x2104 stop code is the key “syscall callback” special case.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/sched.c`
- Purpose: software scheduler for multiplexing many SPU contexts over finite physical SPUs, including priority queues, time slicing, preemption, load average, node affinity, and gang affinity placement.
- Important symbols: `struct spu_prio_array`; `spu_set_timeslice()`; `spu_bind_context()` / `spu_unbind_context()`; `spu_activate()` / `spu_deactivate()` / `spu_yield()`; `grab_runnable_context()`; `find_victim()`; timer callbacks; scheduler thread `spusched_thread()`.
- Dependencies/config: uses `cbe_spu_info` from `spu_base.c`, both ops tables, tracepoints from `sputrace.h`, procfs for `/proc/spu_loadavg`, and many scheduler/task APIs.
- Integration role: core policy engine for non-`NOSCHED` contexts and still partly involved for `NOSCHED` waiting/binding.
- Risks: heavy concurrency: runqueue spinlock, per-context mutex, per-node list mutex, gang affinity mutexes; affinity logic is complex and can restart searches on races; timer-driven preemption plus kthread scanning all SPUs is old-style and nontrivial to reason about.
- Study notes: separate the three concerns: runqueue mechanics, physical bind/unbind mechanics, and gang affinity placement. The file is much easier after that split.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/spu_restore.c`
- Purpose: SPU-side microcode implementing the architectural context-restore sequence after being loaded onto an SPU.
- Important symbols: restore helpers such as `fetch_regs_from_mem()`, `restore_upper_240kb()`, `restore_fpcr()`, `restore_srr0()`, `restore_complete()`, and `main()`.
- Dependencies/config: compiled by SPU toolchain, not host compiler. Depends on SPU intrinsics, `struct spu_lscsa`, and helpers from `spu_utils.h`.
- Integration role: part of the embedded save/restore mechanism generated into headers and used by host-side context switch code.
- Risks: self-modifies the exit sequence in `restore_complete()` based on saved stopped status, so exact binary layout matters; command opcodes are literal numbers; comments document architecture steps and are part of the spec here.
- Study notes: treat it as firmware, not kernel C. The numbered comments align to the Cell SPU context-restore protocol.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/spu_restore_crt0.S`
- Purpose: SPU-side startup/exit assembly wrapper for restore firmware.
- Important symbols: `regs_spill` buffer; `_start`; `exit/_exit`; `exit_fini/_exit_fini`; loop restoring GPRs 16-127, then GPRs 0-15, then `stop SPU_RESTORE_COMPLETE`.
- Dependencies/config: SPU assembly, `SIZEOF_SPU_SPILL_REGS`, and the conventions assumed by `spu_restore.c`.
- Integration role: provides the register-save layout and final architectural exit path that `spu_restore.c` patches at runtime.
- Risks: runtime-patched trailing instructions mean instruction alignment and code size are ABI-critical; comments indicate exact step numbers in the restore sequence.
- Study notes: pair with `spu_restore.c`; the C code handles DMA/control state, this file handles raw register image restoration.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/spu_save.c`
- Purpose: SPU-side microcode implementing the architectural context-save sequence.
- Important symbols: `save_event_mask()`, `save_tag_mask()`, `save_upper_240kb()`, `save_fpcr()`, `spill_regs_to_mem()`, `enqueue_sync()`, `save_complete()`, and `main()`.
- Dependencies/config: same SPU toolchain/firmware context as `spu_restore.c`; uses helpers from `spu_utils.h`.
- Integration role: complementary embedded binary for saving an SPU context back into the host-visible CSA.
- Risks: uses literal MFC opcodes and assumes exact LS/CSA layout; `main()` should never practically return.
- Study notes: the save/restore pair are symmetric by design. Reading both together shows what state is treated as architecturally essential.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/spu_save_crt0.S`
- Purpose: SPU-side assembly entry for context save, primarily responsible for dumping all 128 GPRs before calling `main`.
- Important symbols: `regs_spill`; `_start`; loops saving GPRs; fallback `exit` that does `stop 0x0`.
- Dependencies/config: SPU assembly and `SIZEOF_SPU_SPILL_REGS`.
- Integration role: low-level front-end for `spu_save.c` firmware.
- Risks: correctness depends on register dump ordering/layout matching `struct spu_lscsa`; if `main` returns, it is treated as error.
- Study notes: unlike restore crt0, this file is simpler because save completion is a normal stop-and-signal from C code.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/spu_utils.h`
- Purpose: shared SPU-side helper definitions for save/restore microcode.
- Important symbols: `addr64`, `spu_reg128v`, `struct dma_list_elem`, global `dma_list[15]`, `regs_spill` extern, offset macros `LSCSA_BYTE_OFFSET` / `LSCSA_QW_OFFSET`, and helper routines for event/tag mask setup and DMA list / PUTLLC / tag status flows.
- Dependencies/config: compiled under SPU toolchain with SPU intrinsics and `struct spu_lscsa`.
- Integration role: common firmware utility layer used by both `spu_save.c` and `spu_restore.c`.
- Risks: uses a dummy null pointer struct for offset calculation, which is conventional but layout-sensitive; DMA list size/count assumes the 240KB upper-LS transfer scheme.
- Study notes: this header captures the shared “protocol vocabulary” for SPU context switching.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/spufs.h`
- Purpose: central internal header defining `spufs` data structures, ops tables, constants, helpers, and cross-file prototypes.
- Important symbols: `struct spu_context`, `struct spu_gang`, `struct spu_context_ops`, `struct spufs_inode_info`, `struct spufs_tree_descr`, `struct spufs_coredump_reader`, `spufs_wait` macro, mapping sizes, scheduler flag enums.
- Dependencies/config: pulls in kernel core types plus arch SPU/CSA/info headers; many translation units depend on this file as the internal ABI.
- Integration role: the main shared contract across filesystem, scheduler, hardware/backing ops, coredump, and runtime code.
- Risks: large mutable structs with mixed ownership rules; `spufs_wait` is a nontrivial lock-dropping macro that depends on a local `ctx` symbol and can be easy to misuse; ops table includes members not implemented in the shown backends (`dma_info_read`, `proxydma_info_read` are unused here).
- Study notes: this file is the best map of the subsystem’s state model before diving into individual source files.

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/sputrace.h`
- Purpose: tracepoint definitions for SPU context scheduling/binding activity.
- Important symbols: `TRACE_EVENT(spufs_context, ...)`, wrappers `spu_context_trace()` and `spu_context_nospu_trace()`.
- Dependencies/config: standard tracepoint infrastructure and stringified event-name convention via `__stringify`.
- Integration role: lightweight observability hook used throughout scheduler/context code to emit human-readable transition names with owner TID and SPU number.
- Risks: trace payload is intentionally small; if debugging requires richer state, these events will be insufficient without additional instrumentation.
- Study notes: search for the wrapper macros in the other files to see the main lifecycle transition points the authors considered worth tracing.
