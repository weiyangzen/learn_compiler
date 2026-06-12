# Chunk Research: chunk_1491ac2cbce9_0002

Source path: `sources/valgrind/coregrind/m_syswrap/syswrap-darwin.c`
Line range: 8911-12593

## Scope

This chunk is the tail of Darwin syscall wrapping in Valgrind coregrind. It starts at the base `mach_msg` wrapper, covers most remaining Mach trap wrappers and newer macOS syscall wrappers, then defines the Darwin UNIX syscall table, Mach trap table, machine-dependent trap table, and `ML_(get_darwin_syscall_entry)`.

The code is dispatch and instrumentation glue rather than application logic. The `PRE(...)` functions validate guest registers and guest memory before a real syscall/trap or synthesize a result. The `POST(...)` functions mark kernel-written memory defined, update Valgrind's file-descriptor and Mach-port tracking, and notify the core/tools about VM mapping changes.

## APIs And Entry Points

Visible wrapper entry points include:

- `PRE/POST(mach_msg)` and, for `DARWIN_VERS >= DARWIN_13_00`, `PRE/POST(mach_msg2)`.
- Mach message follow-up handlers: `POST(mach_msg_unhandled)`, `POST(mach_msg_unhandled_check)`, and `POST(mach_msg_host)`.
- Basic Mach trap wrappers for `mach_reply_port`, `mach_thread_self`, `mach_host_self`, `mach_task_self`, semaphore operations, task/pid lookup, Mach time, timers, thread switching, `iokit_user_client_trap`, and signal-return paths.
- Machine-dependent `thread_fast_set_cthread_self`, with separate x86 LDT setup and amd64 `guest_GS_CONST` setup.
- Version-gated wrappers for macOS 10.6 through 13.0, including psynch calls, `fsgetpath`, `fgetattrlist`, kernelrpc Mach VM/port traps, `csops_audittoken`, `sysctlbyname`, `getattrlistbulk`, `openat` family calls, NECP calls, `ulock_*`, `kevent_qos`, `persona`, `getentropy`, `mach_generate_activity_id`, `kevent_id`, port-attribute/type/notification traps, shared-region calls, `task_read_for_pid`, `ulock_wait2`, and `map_with_linking_np`.
- The exported lookup API `ML_(get_darwin_syscall_entry)(UInt sysno)`, which chooses a table based on `VG_DARWIN_SYSNO_CLASS(sysno)` and returns the matching `SyscallTableEntry` or `NULL`.

The table macros in this chunk are part of the local table-building API:

- `MACX_(sysno, name)` creates a Darwin wrapper entry with only a pre-handler.
- `MACXY(sysno, name)` creates a Darwin wrapper entry with pre- and post-handlers.
- `_____(sysno)` maps an unsupported slot to generic `sys_ni_syscall`.

## Control Flow

`PRE(mach_msg)` validates the outgoing header fields when `MACH_SEND_MSG` is present, exports complex message descriptors through `export_complex_message`, validates the receive buffer when `MACH_RCV_MSG` is present, marks the call as possibly blocking, records `MACH_REMOTE` and `MACH_MSGH_ID`, and dispatches to a more specific pre-handler based on the send destination. Messages to host, task, bootstrap, or known thread ports call `mach_msg_host`, `mach_msg_task`, `mach_msg_bootstrap`, or `mach_msg_thread`; receive-only calls use `mach_msg_receive`; all other messages install `POST(mach_msg_unhandled)` so mappings are synchronized after return.

`POST(mach_msg)` handles receive success by marking the rounded message plus trailer initialized, importing out-of-line complex data with `import_complex_message`, then calls the `AFTER` handler selected by the pre-handler. The error path has a FIXME about port-right cleanup. `POST(mach_msg_unhandled)` always calls `ML_(sync_mappings)`, while `POST(mach_msg_unhandled_check)` only logs if sync detects a missed mapping change. `POST(mach_msg_host)` currently special-cases host message id `217` to name a notify port.

`PRE/POST(mach_msg2)` mirrors the `mach_msg` dispatch for macOS 13, but unpacks packed 64-bit arguments for header fields and supports `MACH64_MSG_VECTOR`. Vector mode reads a `mach_msg_vector_t`, validates send data, and marks either `msgv_rcv_addr` or `msgv_data` as receive output. Non-vector mode validates a single buffer sized from send, receive, and optional requested trailer size. Unlike `mach_msg`, this wrapper does not import/export complex descriptors in the visible code.

Most simple Mach wrappers only log and declare register use. Post-handlers for port-producing calls record names and rights: reply ports, thread/task/host self ports, timer ports, audit-session ports, task ports from pid lookup, and special reply ports. Destructive port/timer operations call `record_port_destroy`. Blocking operations set `SfMayBlock`; `mk_timer_destroy` explicitly clears it to avoid a race between deallocation and bookkeeping.

Mach VM kernelrpc traps use `munge_*` helpers to reconstruct 64-bit arguments in 32-bit x86 processes. Allocation/map/protect/deallocate post-handlers notify Valgrind's mapping state through `ML_(sync_mappings)`, `ML_(notify_core_and_tool_of_mmap)`, `ML_(notify_core_and_tool_of_munmap)`, `ML_(notify_core_and_tool_of_mprotect)`, and `VG_(di_notify_vm_protect)`.

The final dispatch flow is table-driven. `ML_(get_darwin_syscall_entry)` selects `ML_(syscall_table)`, `ML_(mach_trap_table)`, or `ML_(mdep_trap_table)` from the syscall class, strips the class with `VG_DARWIN_SYSNO_INDEX`, bounds-checks the selected array, and returns `NULL` for holes or out-of-range syscall numbers.

## State And Data Effects

- The chunk mutates Valgrind global/session state for Mach ports: `vg_host_port`, `vg_task_port`, named/unnamed port records, destroyed port records, and the per-call `MACH_REMOTE`/`MACH_MSGH_ID` context used by Mach message handlers.
- It mutates syscall wrapper flags: common examples are `SfMayBlock`, `SfNoWriteResult`, and `SfPollAfter`.
- It sets synthetic statuses for special cases such as `fake_sigreturn`, unsupported real `sigreturn`, selected `csrctl` behavior, validation failures in NECP/persona/ulock/activity-id calls, and self-targeted code-signing operations in `csops_audittoken`.
- It marks guest memory readable or writable with `PRE_MEM_READ`, `PRE_MEM_WRITE`, `PRE_MEM_RASCIIZ`, `PRE_FIELD_READ`, and `PRE_FIELD_WRITE`, then marks outputs initialized with `POST_MEM_WRITE` or `POST_FIELD_WRITE`.
- It updates file-descriptor tracking for `openat`, `openat_nocancel`, and `guarded_open_dprotected_np` through `POST_newFd_RES`, `ML_(fd_allowed)`, `VG_(close)`, and `ML_(record_fd_open_with_given_name)`.
- It updates thread-local guest architecture state in `thread_fast_set_cthread_self`: x86 allocates/initializes an LDT entry and sets guest GS, while amd64 stores the pthread pointer in `guest_GS_CONST`; both construct machine-dependent Darwin `SysRes` values manually.
- It maintains VM-map state after Mach IPC, IOKit calls, Mach VM traps, and some kqueue/kevent calls.

## Dependencies

This chunk depends heavily on syswrap framework macros and state defined elsewhere in coregrind: `PRE`, `POST`, `ARGn`, `SARGn`, `RES`, `SUCCESS`, `ERR`, `SET_STATUS_*`, `PRE_REG_READ*`, `PRE_MEM_*`, `POST_MEM_WRITE`, `CALL_PRE`, `AFTER`, `POST_FN`, and the `SyscallTableEntry` constructors.

Mach-specific dependencies include Mach message structures and constants (`mach_msg_header_t`, trailers, descriptors, options, port rights, kernel return codes), Darwin syscall-number macros (`__NR_*`, `VG_DARWIN_SYSCALL_CONSTRUCT_*`, `VG_DARWIN_SYSNO_CLASS`, `VG_DARWIN_SYSNO_INDEX`), and OS-version feature gates (`DARWIN_VERS`, `DARWIN_10_6` through `DARWIN_13_00`).

Local cross-chunk dependencies include earlier wrappers and helpers in `syswrap-darwin.c`, such as `mach_msg_receive`, `mach_msg_task`, `mach_msg_bootstrap`, `mach_msg_thread`, `export_complex_message`, `import_complex_message`, `round_msg`, `REQUESTED_TRAILER_SIZE`, `is_task_port`, `is_thread_port`, `name_for_port`, `assign_port_name`, `record_named_port`, `record_unnamed_port`, `record_port_destroy`, `scan_attrlist`, `get1attr`, `common_PRE_sysctl`, and many syscall wrappers referenced by the final tables but defined before this chunk.

Core/tool dependencies include `ML_(sync_mappings)`, mapping notify functions, file-descriptor permission helpers, Valgrind allocation/memory/string/debug APIs, thread-state APIs, signal-frame restoration, and architecture-specific Darwin `SysRes` constructors.

## Risks And Invariants

- `mach_msg` correctness is central. Missing complex descriptor import/export or mapping synchronization can leave Valgrind's shadow memory and VM map inconsistent after out-of-line memory, port rights, or arbitrary service replies.
- `mach_msg2` validates vector and non-vector buffers but does not visibly call `export_complex_message` or `import_complex_message`; if complex `mach_msg2` traffic carries out-of-line memory, cross-checking against newer Darwin IPC behavior is needed.
- Several wrappers intentionally say `FIXME`, `BOGUS`, or "mem effects unknown". Examples include psynch wrappers, many Mach port traps, `iopolicysys`, `process_policy`, guarded write variants, `bsdthread_ctl`, `shared_region_map_and_slide_np`, and `map_with_linking_np`. These are likely incomplete for precise Memcheck definedness and resource tracking.
- Many post-handlers assert `SUCCESS` before marking outputs. If Darwin can partially write output buffers on selected errors, the wrappers may under-mark initialized memory or assert unexpectedly.
- Some print paths dereference guest pointers directly before `PRE_MEM_READ` validation, such as option or path fields in several wrappers. That is common in this file but risky if tracing touches invalid guest memory.
- The 32-bit `munge_*` helpers are ABI-sensitive. A wrong helper for a kernelrpc trap silently corrupts decoded addresses/sizes and therefore mapping notifications.
- File-opening wrappers must preserve fd-limit enforcement and fd tracking. Missing `ML_(fd_at_check_allowed)` appears in `unlinkat` in this chunk while sibling `*at` wrappers call it, which may be deliberate or a gap requiring cross-check.
- `map_with_linking_np` has a suspicious empty conditional shape: `if (ARG2 == 0 || ARG2 > MWL_MAX_REGION_COUNT)` immediately followed by `if (ARG1)`. There is no visible failure status for invalid region counts.
- The syscall and trap tables must remain index-aligned with Darwin syscall numbers. Conditional compilation holes are semantically important; inserting or removing entries incorrectly shifts all later wrappers.
- `ML_(get_darwin_syscall_entry)` assumes table order and `VG_DARWIN_SYSNO_INDEX` alignment are correct. A valid table entry with a missing `before` function is treated as unsupported by returning `NULL`.

## Unresolved Cross-Chunk References

- The specific Mach message pre-handlers called from `mach_msg`/`mach_msg2` are defined earlier: `mach_msg_receive`, `mach_msg_task`, `mach_msg_bootstrap`, `mach_msg_thread`, and service-specific request handlers that may set `AFTER`.
- The helper implementations for complex Mach IPC, port tracking, mapping sync, attrlist scanning, sysctl handling, fd checks, and many named syscall wrappers referenced in `ML_(syscall_table)` are outside this chunk.
- The source of constants and structures prefixed `VKI_`, Mach structure definitions, and syscall-number definitions are in Darwin VKI headers and generated platform headers outside this range.
- Architecture-specific behavior for signal frame destruction and guest segment state depends on `m_sigframe`, VEX guest-state definitions, and Darwin `SysRes` constructors outside this chunk.
- The final table starts in this chunk but references wrappers from the entire file. A complete per-file report must reconcile earlier wrapper definitions with the table entries, but this chunk report intentionally does not produce that merged view.
