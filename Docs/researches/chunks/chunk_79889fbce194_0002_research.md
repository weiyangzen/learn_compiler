# Chunk Research: chunk_79889fbce194_0002

Source: `sources/valgrind/coregrind/m_syswrap/syswrap-solaris.c`
Line range: 7533-11151

## Scope

This chunk is the final large Solaris-specific syswrap section. It begins in the tail of `PRE(sys_getpagesizes)`, completes that wrapper's post hook, then defines many `PRE(...)` and `POST(...)` syscall wrappers for Solaris locality groups, resource usage, event ports, polling, Trusted Extensions labels, ACLs, audit control, timers, doors, processor sets, zones, sockets, user-user copy, unmount, and fasttrap calls. It then closes the PRE/POST macro region and defines the Solaris syscall and fasttrap dispatch tables plus `ML_(get_solaris_syscall_entry)`.

The chunk is mostly syscall metadata: each wrapper tells Valgrind which guest registers are read, which client memory ranges are read before the syscall, which ranges are written by the kernel, which syscalls may block, and how returned file descriptors or kernel-created mappings should be recorded.

## APIs And Dispatch Entries

Visible wrappers and helper APIs:

- `PRE/POST(sys_getpagesizes)` annotates the `getpagesizes` output array.
- `PRE/POST(sys_lgrpsys)` handles locality group subcodes: `MEMINFO`, `GENERATION`, `VERSION`, and `SNAPSHOT`.
- `PRE/POST(sys_rusagesys)` covers getrusage variants and `GETVMUSAGE`.
- `PRE/POST(sys_port)` wraps Solaris event ports: create, associate/dissociate, send/sendn, get/getn, alert, and dispatch.
- `PRE/POST(sys_pollsys)` handles Solaris `pollsys`, including optional timeout and temporary sanitized signal-mask storage.
- `PRE/POST(sys_labelsys)` handles Trusted Extensions label syscalls such as `syslabeling`, TNDB operations, `getlabel`, `fgetlabel`, and optional clearance operations.
- `PRE/POST(sys_acl)` and `PRE/POST(sys_facl)` wrap path and fd ACL/ACE operations.
- `PRE/POST(sys_auditsys)` implements a large audit subdispatcher for BSM audit IDs, audit records, audit info, audit door fd validation, address-aware audit info, and many `auditctl` commands.
- `PRE(sys_p_online)`, `PRE(sys_sigqueue)`, clock and timer wrappers, and timer post hooks cover processor online state, queued signals, clocks, and POSIX timers.
- Door helpers `pre_check_and_close_fds`, `post_record_fds`, repository-door hooks, `door_call_*`, and `door_return_*` provide protocol-aware memory checking and fd bookkeeping for Solaris doors.
- `PRE/POST(sys_door)` is the main door subdispatcher for create, revoke, info, call, return, setparam, and several explicitly unimplemented door operations.
- `PRE/POST(sys_schedctl)` records the per-thread `schedctl` shared page and informs the address-space manager and tools about kernel-created anonymous memory.
- `PRE/POST(sys_pset)` covers processor-set management and list/info output sizing.
- `PRE/POST(sys_resolvepath)`, `PRE/POST(sys_lwp_mutex_timedlock)`, `PRE/POST(sys_lwp_rwlock_sys)`, and `PRE/POST(sys_lwp_sema_timedwait)` handle pathname resolution and timed LWP synchronization primitives.
- `PRE/POST(sys_zone)` wraps zone create/destroy/getattr/enter/list/shutdown/lookup/boot/setattr/datalink operations and optional defunct-zone operations.
- Solaris socket wrappers cover `so_socket`, `so_socketpair`, bind/listen/accept/connect/shutdown, send/recv variants, peer/name/option getters, and `setsockopt`.
- `PRE/POST(sys_lwp_mutex_unlock)`, `PRE(sys_lwp_mutex_register)`, `PRE/POST(sys_uucopy)`, and `PRE(sys_umount2)` handle the final classic syscalls in this file.
- Fasttrap wrappers include `fast_gethrtime`, `fast_gethrvtime`, `fast_gethrestime`, `fast_getlgrp`, and optional `fast_gethrt`/`fast_getzoneoffset`.
- `syscall_table[]` maps Solaris classic syscall numbers to generic, Solaris, or platform-specific wrappers via `GENX_`, `GENXY`, `SOLX_`, `SOLXY`, `PLAX_`, and `PLAXY`.
- `fasttrap_table[]` maps Solaris fasttrap numbers.
- `ML_(get_solaris_syscall_entry)(UInt sysno)` selects the classic or fasttrap table from `VG_SOLARIS_SYSNO_CLASS(sysno)`, indexes it with `VG_SOLARIS_SYSNO_INDEX(sysno)`, and returns the table entry when a `before` hook exists.

## Control Flow

Most wrappers are subcode switch statements. Unsupported subcodes call `VG_(unimplemented)(...)` and then treat the path as not reached; post wrappers generally assert with `vg_assert(0)` if a post-time subcode is impossible relative to the pre wrapper.

`sys_lgrpsys` reads or writes different fields based on the locality-group subcode. For `MEMINFO`, the wrapper first checks the top-level `vki_meminfo_t`, then uses its embedded pointers and counts to annotate input address arrays, info-request arrays, output data, and validity arrays. `SNAPSHOT` marks an output buffer and posts only `RES` bytes.

`sys_rusagesys` separates fixed-size `struct rusage` output from `GETVMUSAGE`, where the user-provided `nres` count controls the output array size. `GETVMUSAGE` is marked as may-block.

`sys_port` masks `ARG1` with `VKI_PORT_CODE_MASK` and dispatches by event-port opcode. It is strict about port fds for all operations except create and sendn, validates source fds for `PORT_SOURCE_FD`, inspects `struct file_obj` names for `PORT_SOURCE_FILE`, records new port fds after create, and only posts `sendn` error memory if the result indicates a partial failure. `PORT_GETN` uses the low 32 bits of `RES` as the returned event count.

`sys_pollsys` iterates each `pollfd`, marks `fd` and, for nonnegative fds, `events` as read, and always marks `revents` as written. If a signal set is supplied and dereferenceable, it allocates a Valgrind-owned copy, sanitizes it, and replaces `ARG4` with the copy until the post hook frees it. If the guest signal mask is not dereferenceable, `ARG4` is set to sentinel value `1` so the post hook will not free it.

`sys_labelsys`, `sys_acl`, `sys_facl`, and `sys_auditsys` are all nested subdispatchers where the chosen operation determines whether `ARG` pointers are read, written, or ignored. The audit wrapper contains the widest nested control flow in this section; `VKI_BSM_AUDITCTL` dispatches again on `ARG2` and annotates structures such as policy masks, queue controls, event class maps, audit process info, kernel audit info, and address-aware audit info.

`sys_sigqueue` does not leave execution to the common syscall path in the ordinary way. It validates the signal, handles SIGKILL against Valgrind-managed threads through `ML_(do_sigkill)`, otherwise issues `VG_(do_syscall5)` directly, stores the status with `SET_STATUS_from_SysRes`, optionally traces the queued signal, and requests signal polling after the syscall.

The door code has the most stateful control flow. Door-call pre hooks identify a door service by fd pathname or by a registered `OpenDoor` hook, then perform protocol-specific memory checks for KCF, name-service cache, repository doors, or a generic fallback. Door-call post hooks annotate response buffers and register client repository doors when descriptor passing returns a new door fd. Door-return hooks reverse the direction: they infer the door service from the current thread's stored server procedure, check server response data before `door_return`, and annotate client request data after it returns.

`sys_door` dispatches on `ARG6`. `DOOR_CALL` validates the target fd, reads the `vki_door_arg_t`, checks request data, validates and possibly pre-records released fds, and marks the receive buffer writable. `DOOR_RETURN` additionally marks stack and frame registers as read/written, calls `door_return_pre_mem_data`, handles descriptor environments, sets `tst->os_state.in_door_return`, and clears `door_return_procedure` before entering the kernel. The post hook clears `in_door_return`, updates register definedness, warns if pre-recorded fd state may now be wrong after certain failures, records server/client doors, detects kernel-created rbuf mappings, annotates returned door result data, and records returned fds.

`sys_schedctl` is another kernel-created mapping path. The post hook asserts stable per-thread `schedctl_data`, maps a page in the address-space manager if needed, optionally adds execute permission under `SOLARIS_SCHEDCTL_PAGE_EXEC`, checks neighboring redzones, then marks the exact `struct vki_sc_shared` as new tool-visible memory.

`sys_pset` and `sys_zone` preserve user-provided capacity values across the syscall by stashing counts in unused arguments or by rereading count pointers in post hooks. The pset list/info paths use `ARG6` to remember the input capacity and post only `MIN(returned_count, original_capacity)` entries. Zone list/datalink operations read a count pointer before the syscall and post arrays sized by the updated count.

Socket wrappers mostly delegate detailed memory behavior to generic socket helpers. Solaris-specific differences include extra `version` parameters, optional `SOLARIS_NEW_ACCEPT_SYSCALL` flags, `so_socket` using `generic_POST_sys_socket`, `so_socketpair` connecting two pre-existing sockets while still defending against newly returned unallowed fds, and explicit strict fd checks for `shutdown` and `getpeername`.

`ML_(get_solaris_syscall_entry)` is the final dispatch function. It chooses `syscall_table` for classic syscalls or `fasttrap_table` for fasttraps, bounds-checks the index, filters out empty entries by checking `before`, and returns `NULL` for unwrapped syscalls.

## State And Memory Effects

The wrappers mutate Valgrind syscall state through the standard syswrap macros and flags:

- `*flags` is set for blocking or special post behavior on `rusagesys(GETVMUSAGE)`, `port`, `pollsys`, `sigqueue`, timers, door calls, LWP timed locks/semaphores/rwlocks, zone/socket operations, and `umount2`.
- `ARG4` in `sys_pollsys` is deliberately rewritten to either a Valgrind-allocated sanitized signal mask or the sentinel `1`.
- `ARG6` in `sys_pset` stores original array capacities for post-time truncation in `PSET_INFO` and `PSET_LIST`.
- `ThreadState.os_state.in_door_return`, `door_return_procedure`, and `schedctl_data` are updated by door and schedctl wrappers.
- Door fd metadata is updated through `door_record_server`, `door_record_revoke`, `door_record_client`, `door_find_by_fd`, and `door_find_by_proc`.
- File-descriptor tracking is updated with `ML_(record_fd_open_named)`, `ML_(record_fd_open_nameless)`, and `ML_(record_fd_close)` for ports, doors, sockets, and door descriptor passing.
- Address-space state is updated for kernel-created door buffers and schedctl pages through `ML_(notify_core_and_tool_of_mmap)`, `VG_(am_notify_client_mmap)`, and `VG_TRACK(new_mem_mmap, ...)`.
- Optional fasttrap post hooks call `VG_(change_mapping_ownership)(RES, False)` for returned kernel mappings.

The memory annotation surface is broad: fixed structures, arrays sized by input counts, arrays sized by returned counts, strings, nested strings inside protocol buffers, socket buffers, signal masks, fd descriptor arrays, and per-object fields in LWP synchronization primitives. Several wrappers use `ML_(safe_to_deref)` before reading guest-controlled fields that determine further memory ranges.

## Dependencies

This chunk depends on the syswrap macro environment established earlier in the file: `PRE`, `POST`, `PRE_REG_READ*`, `PRE_MEM_READ`, `PRE_MEM_WRITE`, `POST_MEM_WRITE`, `PRE_FIELD_READ`, `POST_FIELD_WRITE`, `SET_STATUS_*`, `ARGn`, `SARGn`, `RES`, `ERR`, `SUCCESS`, `FAILURE`, and syscall flag constants.

It depends heavily on Solaris VKI definitions for syscall numbers, subcodes, structures, and constants: locality groups, resource usage, event ports, Trusted Extensions labels, ACL/ACE records, BSM audit structures, door descriptors and results, repository and nscd door protocols, schedctl shared data, processor sets, zones, sockets, LWP locks, fasttraps, and feature macros such as `SOLARIS_TSOL_CLEARANCE`, `SOLARIS_AUDITON_STAT`, `SOLARIS_REPCACHE_PROTOCOL_VERSION`, `SOLARIS_PSET_GET_NAME`, `SOLARIS_ZONE_DEFUNCT`, `SOLARIS_NEW_ACCEPT_SYSCALL`, `SOLARIS_GETHRT_FASTTRAP`, and `SOLARIS_GETZONEOFFSET_FASTTRAP`.

It also depends on Valgrind core/helper APIs:

- fd policy and tracking: `ML_(fd_allowed)`, `ML_(fd_recorded)`, `ML_(record_fd_open_named)`, `ML_(record_fd_open_nameless)`, `ML_(record_fd_close)`, `ML_(find_fd_recorded_by_fd)`.
- generic socket helpers: `ML_(generic_PRE_sys_bind)`, `ML_(generic_PRE_sys_accept)`, `ML_(generic_POST_sys_accept)`, `ML_(generic_PRE_sys_connect)`, `ML_(generic_PRE_sys_recv*)`, `ML_(generic_POST_sys_recv*)`, `ML_(generic_PRE_sys_send*)`, `ML_(generic_PRE_sys_getsockname)`, `ML_(generic_POST_sys_getsockname)`, `ML_(generic_PRE_sys_setsockopt)`, `ML_(buf_and_len_pre_check)`, and `ML_(buf_and_len_post_check)`.
- memory/address helpers: `ML_(safe_to_deref)`, `ML_(valid_client_addr)`, `VG_(am_find_anon_segment)`, `VG_(am_find_nsegment)`, `VG_(am_notify_client_mmap)`, `ML_(notify_core_and_tool_of_mmap)`, `VG_TRACK`.
- signal and syscall helpers: `ML_(client_signal_OK)`, `ML_(do_sigkill)`, `VG_(do_syscall5)`, `VG_(sanitize_client_sigmask)`, `VG_(get_ThreadState)`, `VG_(get_SP)`.
- door registry helpers and types defined outside this chunk: `OpenDoor`, `door_find_by_fd`, `door_find_by_proc`, `door_record_server`, `door_record_client`, `door_record_revoke`, and `nr_doors_recorded`.

The final syscall table depends on wrappers defined in earlier chunks of this same file and wrappers from generic or platform-specific syswrap files. `SOLX_` and `SOLXY` select this file's Solaris wrappers; `PLAX_` and `PLAXY` select x86/amd64 Solaris wrappers; `GENX_` and `GENXY` select generic wrappers.

## Risks

- This chunk starts mid-wrapper, so the full `PRE(sys_getpagesizes)` declaration and argument-read setup are outside the line range. Any merged report should connect line 7533 back to the earlier `getpagesizes` pre hook.
- Many post hooks dereference guest pointers after syscall success using counts or fields the kernel may have changed. The intended pattern is common in syswraps, but it relies on successful syscalls returning coherent structures.
- Several array sizes are computed from signed arguments or guest fields, for example `SARG2 * minfo->mi_info_count`, `ARG4 * sizeof(...)`, `SARG4 * sizeof(int)`, or descriptor counts. Incorrect signedness or overflow handling could create wrong memory annotations.
- `sys_facl` marks only `sizeof(vki_aclent_t)` or `sizeof(vki_ace_t)` for set operations instead of `ARG3 * sizeof(...)`, unlike `sys_acl`. That may be intentional for Solaris kernel behavior, but it is visibly asymmetric and worth checking against surrounding chunks or tests.
- `sys_auditsys` post handling for `VKI_A_GETPINFO_ADDR` uses `sizeof(struct auditpinfo_addr)` while the pre path uses `struct vki_auditpinfo_addr` and `ARG4` as a length. If these differ, post definedness could be wrong.
- Door fd release bookkeeping is knowingly approximate. The code records released fds in pre wrappers because door calls can block for a long time, then warns after certain failures because the pre-recorded close information may be incorrect.
- Door protocol parsing is partial. Unknown doors either get a generic full-buffer read/write treatment or are relaxed under `--sim-hints=lax-doors`, both of which can hide real protocol requirements or cause false positives.
- Some door operations are explicitly unimplemented: bind, unbind, unrefsys, ucred, getparam, repository door return, and child/parent nscd protocol cases.
- `sys_pollsys` allocates a sanitized signal-mask copy and relies on `ARG4` sentinel discipline for freeing; future changes to post-on-failure behavior must preserve that invariant.
- Kernel-created mappings for doors, schedctl, and fasttraps must stay synchronized with address-space manager behavior. Missing notification would make tools believe valid client memory is unmapped or undefined.
- The syscall table is highly conditional. Build configurations with different Solaris/illumos feature macros can change which wrappers are present at particular syscall numbers.

## Unresolved Cross-Chunk References

- The chunk begins inside `PRE(sys_getpagesizes)`; its opening lines and register declarations are in the previous chunk.
- The definitions of `PRE`, `POST`, syscall argument macros, `SC2`/`SC3`, wrapper-entry macros, and most Valgrind syswrap helper macros are earlier in this file or shared syswrap headers.
- Door registry types and helpers (`OpenDoor`, `door_find_by_fd`, `door_find_by_proc`, `door_record_*`, and `nr_doors_recorded`) are used here but defined earlier in `syswrap-solaris.c`.
- Many wrappers referenced in `syscall_table[]` are defined before line 7533 or in generic/platform-specific files, including process, file, IPC, signal, mmap, stat, LWP, and 64-bit x86 Solaris wrappers.
- The exact Solaris VKI struct layouts and subcode numeric values are defined in Valgrind's Solaris VKI headers, not in this chunk.
- The behavior of `GENX_`, `GENXY`, `WRAPPER_ENTRY_X_`, `WRAPPER_ENTRY_XY`, `VG_SOLARIS_SYSNO_CLASS`, and `VG_SOLARIS_SYSNO_INDEX` is outside this chunk but determines final dispatch semantics.
