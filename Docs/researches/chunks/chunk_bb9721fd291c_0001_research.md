# Chunk Research: chunk_bb9721fd291c_0001

Source path: `sources/valgrind/coregrind/m_syswrap/syswrap-darwin.c`
Line range: 1-8910

## Scope

This chunk is the first and largest visible section of Valgrind coregrind's Darwin syscall wrapper implementation. It is compiled only under `VGO_darwin` and defines Darwin-specific thread bootstrap/termination plumbing, duplicate-suppressed diagnostics, Mach port tracking, mapping resynchronization, a broad set of Unix/BSD syscall PRE/POST wrappers, asynchronous I/O bookkeeping, Mach message descriptor import/export helpers, many MIG message decoders for host/task/thread/bootstrap messages, and helper predicates for task/thread ports.

The chunk ends immediately after `is_task_port()` and the `mach_msg: base handlers` section banner. The actual `PRE(mach_msg)` body starts just after this line range, so this chunk contains most specialized Mach-message handlers but not the base dispatcher that reads a generic `mach_msg` and invokes them.

## APIs And Entry Points

The thread lifecycle API surface includes `VG_(main_thread_wrapper_NORETURN)`, `start_thread_NORETURN`, `VG_(cleanup_thread)`, `allocstack`, `find_stack_segment`, and local helpers `thread_wrapper` and `run_a_thread_NORETURN`. These functions allocate Valgrind stacks, acquire the Big Lock, start `VG_(scheduler)`, notify tools about thread first instruction and low-level exit/create events, deregister stacks, and perform Darwin-specific thread termination.

The diagnostic and tracking helpers include:

- `log_decaying`, backed by `decaying_string_table`, which prints repeated unknown-message warnings only at power-of-two repetition counts.
- Mach port tracker functions `record_named_port`, `assign_port_name`, `record_port_mod_refs`, `record_port_insert_rights`, `record_port_dealloc`, `record_port_destroy`, `record_unnamed_port`, `name_for_port`, `port_exists`, `port_create_vanilla`, and `VG_(show_open_ports)`.
- Kdebug helper tables and `kdebug_debugid` for formatting trace/debug IDs on newer Darwin versions.
- `ML_(sync_mappings)`, which asks the address-space manager for changed segments and notifies core/tool mmap, munmap, and mprotect paths.

The syscall-wrapper API is created by the `PRE(name)` and `POST(name)` macros, plus `PRE_FN`, `POST_FN`, `CALL_PRE`, and `CALL_POST`. The chunk defines many Darwin Unix wrappers: `ioctl`, `fcntl`, semaphores, `kqueue`/`kevent`/`kevent64`, workqueue and `bsdthread_register`, process exit and signal wrappers, extended attributes, shared memory, extended stat/open/access/chmod calls, `getattrlist`/`setattrlist`/directory attribute calls, `fsctl`, `posix_spawn`, sockets, pipes, filesystem stats, audit, `mmap`, `__sysctl`, signal masks, `proc_info`, and `aio_*`.

The Mach/MIG API surface includes descriptor helpers `desc_size`, `import_complex_message`, `export_complex_message`, and packed descriptor pre-read helpers. It also defines specialized PRE/POST handlers for host messages, task and Mach port messages, VM/mach_vm messages, thread messages, bootstrap messages, and receive-only Mach messages. The visible handlers cover IDs such as host info/page size/clock/special port, bootstrap register/look up, mach port allocate/deallocate/mod refs/destroy/insert/extract/get attributes, task special ports/threads/info/suspend/resume, semaphores, VM allocation/deallocation/protect/map/remap/read/copy, thread terminate/create/create_running/suspend/resume/get_state/policy/info, and voucher extraction trap stubs.

## Control Flow

Thread startup flows through `VG_(main_thread_wrapper_NORETURN)` or `start_thread_NORETURN`, both ending in `run_a_thread_NORETURN`. `thread_wrapper` initializes the thread's Valgrind state, acquires the Big Lock, enables error reporting, records Darwin LWP/threadgroup state, and runs `VG_(scheduler)`. `run_a_thread_NORETURN` handles tool exit notifications, stack deregistration, last-thread shutdown via `m_main_shutdown_actions_NORETURN`, or per-thread exit through `VG_(exit_thread)` and a Darwin termination path.

Syscall control flow follows Valgrind's PRE/POST convention. PRE wrappers validate register arguments, annotate client memory as read or write, set scheduler flags such as `SfMayBlock`, `SfPollAfter`, or `SfPostOnFail`, sometimes rewrite syscall arguments, and sometimes complete the syscall internally with `SET_STATUS_*`. POST wrappers run only after successful calls unless flags request failure posts; they mark output memory initialized, update fd/port/address-space trackers, and occasionally alter syscall status.

`posix_spawn` has exec-like control flow. It validates the executable, decides whether the child should be traced, rewrites the executable path to the Valgrind launcher when tracing, clones and cleans the environment, builds a new argv vector containing Valgrind arguments and the target executable, rewrites `ARG2`, `ARG5`, and `ARG6`, and lets the kernel syscall proceed.

Mach message control flow is split across specialized handlers and a base dispatcher outside this chunk. The specialized `PRE(mach_msg_host)`, `PRE(mach_msg_task)`, `PRE(mach_msg_thread)`, and `PRE(mach_msg_bootstrap)` switch on `msgh_id` magic numbers and call the concrete PRE handler. Concrete PRE handlers decode packed request structs, save values in per-thread `os_state.mach_args`, set `AFTER` to the matching POST function, and sometimes adjust blocking behavior to avoid races. Concrete POST handlers parse replies and update port/memory/thread state.

`ML_(sync_mappings)` implements a filter before performing expensive address-space resynchronization. It classifies known high-frequency resync points by `when`, `where`, and `num`, may skip checks except every twentieth or every thousandth request, grows a `ChangedSeg` buffer until `VG_(get_changed_segments)` succeeds, and then reports added/removed mappings to core and tool layers.

## State

Global Darwin state in this chunk includes saved Mach ports `vg_host_port`, `vg_task_port`, and `vg_bootstrap_port`; pthread/workqueue bootstrap data `pthread_starter`, `wqthread_starter`, `pthread_structsize`, and `pthread_tsd_offset`; and AIO state `aiocbp_table` plus `aio_init_done`.

Per-thread state is stored in `ThreadState` and its `os_state`: Darwin LWP ID, threadgroup, Valgrind stack base/init SP, stack registration ID, exit code, workqueue jump buffer validity, pthread hijack arguments, child synchronization semaphores, saved Mach message arguments, saved remote port/message ID, and the selected `post_mach_trap_fn`.

The Mach port tracker uses a linked list of `OpenPort` nodes with port name, right-type bitset, send-right refcount, optional human-readable name, allocation `ExeContext`, and list links. It tracks receive/send/send-once rights for ports in the current task, names bootstrap/host/task/thread/memory/semaphore ports, and prints leak-like summaries at exit.

Address-space state is updated through Valgrind core notifications. The chunk explicitly notifies mappings for `mmap`, `vm_allocate`, `mach_vm_allocate`, `vm_map`, `vm_remap`, `mach_vm_remap`, out-of-line Mach message memory, and memory entries; notifies unmaps for `vm_deallocate`, `mach_vm_deallocate`, `bsdthread_terminate`, and deallocating OOL descriptors; and notifies protection changes for `vm_protect`/`mach_vm_protect`.

The chunk also tracks external effects for file descriptors (`POST_newFd_RES`, `ML_(fd_allowed)`, `record_fd_open_*`), signals (`VG_(do_sys_sigaction)`, `VG_(do_sys_sigprocmask)`), dyld cache library loads after failed `stat64`, thread names via `proc_info`, and asynchronous read buffers via `aio_read`/`aio_return`.

## Dependencies

This code depends heavily on Valgrind core headers: basics, vki ABI types and syscall numbers, thread state, address-space manager, xarrays, client state, debuginfo, translation invalidation, libc shims, Mach support, scheduler, signals, stacks, syscall dispatch, and tool interfaces. It also depends on private syswrap headers for generic wrappers, Darwin-specific thread-building/hijack declarations, and syscall template macros.

External platform dependencies include Mach headers (`mach/mach.h`, `mach/mach_vm.h`), POSIX semaphores, `sys/kdebug.h`, Darwin/XNU MIG message layouts, Mach message descriptor packing, Mach port right constants, BSD syscall numbers, and many `VKI_*` mirror structs/constants.

Architecture and OS-version conditionals are central. Code paths vary by `VGP_x86_darwin`, `VGP_amd64_darwin`, `VGA_x86`, `VGA_amd64`, `VG_WORDSIZE`, and many `DARWIN_VERS` checks. Thread exit assembly, syscall result constructors, Mach descriptor layouts, workqueue registration, fcntl commands, attrlist fields, dyld cache behavior, and message IDs all depend on those conditionals.

The Mach message handlers depend on the base `PRE(mach_msg)`/`POST(mach_msg)` logic outside this chunk to validate raw messages, set `MACH_REMOTE`/`MACH_MSGH_ID`, import/export complex descriptors, dispatch to receiver-specific handlers, and run the selected `AFTER` POST callback.

## Risks And Edge Cases

Several parts are intentionally approximate. Comments mark many `FIXME` or `BOGUS` areas, including `thread_create`, `task_get_exception_ports`, port-set tracking, VM copy initialization-state propagation, Mach max-protection handling, exact `kauth_filesec` sizing, guarded file APIs, `connectx`, voucher extraction, and some fcntl/fsctl/ioctl cases.

The Mach port tracker is best-effort. It assumes the current task for many operations, prints warnings for remote-task mutations, has comments noting imprecision, and sometimes creates vanilla placeholder entries to avoid assertion failures when earlier wrappers missed a port.

Thread termination is race-sensitive. Older Darwin paths explicitly mention an exit race, and newer paths use inline assembly to mark a `ThreadState` empty immediately before `bsdthread_terminate` so another virtual thread cannot reuse the stack while cleanup is still executing.

`ML_(sync_mappings)` trades correctness risk for performance. It intentionally skips many known noisy resync requests and forces only periodic checks. A stale or incomplete filter for a Darwin version can miss mapping changes until a later forced check, which affects tool memory maps and debug info visibility.

Many MIG request/reply structs are hand-written with `#pragma pack(4)` and magic message IDs. Any XNU ABI drift, word-size mismatch, or incorrect field count can make the wrapper read or write the wrong client memory, miss output initialization, or corrupt state tracking.

Some wrappers inspect client memory after only `safe_to_deref` or after the kernel has accepted a buffer. This is pragmatic for variable formats such as `access_extended` and attrlists but can miss pre-syscall invalid-memory diagnostics or trust kernel-validated layout assumptions.

The chunk mixes local syscall emulation with real syscall forwarding. Wrappers such as signal masks, `sigaction`, `aio_return`, `csops`, `__disable_threadsignal`, self `thread_terminate`, and `exit` may set status internally, so callers must understand whether the kernel will actually be entered.

## Unresolved Cross-Chunk References

The base `PRE(mach_msg)` and following `POST(mach_msg)` implementation begin after line 8910. Those functions are required to understand exactly how the specialized Mach handlers in this chunk are selected, how complex messages are imported/exported, how `AFTER` is invoked, and how send/receive memory ranges are marked.

Later chunks contain `mach_msg2`, scalar Mach trap wrappers, pthread synchronization wrappers, kernelrpc trap wrappers, newer Darwin syscall wrappers, and the syscall table. Whole-file behavior cannot be finalized from this chunk alone because syscall registration and many post-10.12 handlers are outside the requested range.

Definitions for `build_thread`, `hijack_thread_state`, `pthread_hijack_asm`, `wqthread_hijack_asm`, `thread_state_from_vex`, Mach syscall result constructors, `ML_(notify_core_and_tool_*)`, generic syswrap helpers, and `MACH_ARG` union fields are declared or implemented outside this chunk.

The first line starts at the file top, so no earlier same-file context is missing. However, the entire file is under `#if defined(VGO_darwin)`, and the matching final `#endif`, syscall table mappings, and any trailing architecture-specific definitions are in later chunks.
