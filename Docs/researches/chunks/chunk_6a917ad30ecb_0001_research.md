# Chunk Research: chunk_6a917ad30ecb_0001

Source: `sources/valgrind/coregrind/m_syswrap/syswrap-solaris.c`

Line range: 1-7532

## Scope

This chunk covers the start of Valgrind's Solaris syscall wrapper implementation through the beginning of `PRE(sys_getpagesizes)`. It includes Solaris thread bootstrap/teardown, context save/restore, stack and schedctl bookkeeping, door descriptor metadata structures, syscall wrapper declarations, and a large set of PRE/POST wrappers for process, filesystem, IPC, signal, VM, ELF object mapping, LWP, STREAMS, and synchronization syscalls.

The final lines in this chunk stop mid-function at the `PRE(sys_getpagesizes)` register declaration. The full `sys_getpagesizes` implementation is outside this chunk.

## APIs and Entry Points

- Runtime/thread entry points:
  - `VG_(main_thread_wrapper_NORETURN)`, `ML_(start_thread_NORETURN)`, `run_a_thread_NORETURN`, and `thread_wrapper` bootstrap Valgrind-managed Solaris LWPs onto Valgrind stacks and enter `VG_(scheduler)`.
  - `ML_(allocstack)` lazily allocates per-thread Valgrind stacks via `VG_(am_alloc_VgStack)`.
  - `VG_(cleanup_thread)` releases x86 Solaris GDT state.
  - `VG_(syswrap_init)` registers the child post-fork cleanup hook for schedctl pages.
- Context and stack APIs:
  - `VG_(save_context)` writes a complete client `vki_ucontext_t`, including flags, old context, sigmask, stack, and machine context.
  - `VG_(restore_context)` consumes a client `vki_ucontext_t`, updates oldcontext, signal mask, altstack/client stack, architecture state, and marks dead stack bytes on stack unwinds.
  - `set_stack` updates Valgrind's known client stack bounds and stack registration ID.
- Address-space/data APIs:
  - `VG_(change_mapping_ownership)` converts startup kernel/shared anonymous mappings from Valgrind-owned to client-owned memory and emits `VG_TRACK(new_mem_startup)`.
  - `VG_(setup_client_dataseg)` creates the Solaris `brk` data segment plus one-page reservation.
  - `VG_(track_client_dataseg)` announces and initially kills the brk range for the active tool.
  - `ML_(fletcher32)` and `ML_(fletcher64)` provide checksum helpers.
- Door tracking APIs:
  - `OpenDoor` records server doors by server procedure and client doors by fd plus optional memory hooks.
  - `door_record_server`, `door_record_client`, `door_record_revoke`, `door_record_server_fattach`, `door_find_by_proc`, and `door_find_by_fd` maintain a global linked list. In this chunk the list is created and partly maintained; later door syscall wrappers are outside this chunk.
- Syscall wrappers:
  - The chunk declares the Solaris syscall wrapper templates and implements wrappers from `sys_exit` through the opening of `sys_getpagesizes`.
  - Wrapper families covered include spawn/exec/fork, open/openat/proc fakes, stat/readlink/mount/path APIs, SysV shared memory and semaphores, ioctl, fcntl, signal APIs, context APIs, priocntl, mmap/mmapobj/memcntl, STREAMS messages, LWP creation/control/private storage, LWP semaphores/mutexes/conds, and pread/pwrite.

## Control Flow

- Thread lifecycle starts in `VG_(main_thread_wrapper_NORETURN)` for tid 1 or `ML_(start_thread_NORETURN)` for new LWPs. Both allocate/use a Valgrind stack and call `run_a_thread_NORETURN`.
- `thread_wrapper` acquires the Big Lock, initializes per-thread error reporting and `os_state.lwpid/threadgroup`, then runs `VG_(scheduler)`. On return it expects the thread to be exiting but still runnable/running under Valgrind.
- `run_a_thread_NORETURN` performs shutdown logic after scheduler return:
  - Counts non-daemon and daemon living threads.
  - Marks schedctl pages unmapped for tools, deregisters client stacks, and sends `VG_TRACK(pre_thread_ll_exit)`.
  - If this is the last non-daemon thread, it invokes `m_main` shutdown actions and may convert a thread exit into process exit if only daemon threads remain.
  - Otherwise it calls `VG_(exit_thread)` and uses inline architecture-specific Solaris `lwp_exit` assembly after marking the `ThreadState` empty.
- Syscall wrappers follow the Valgrind PRE/POST pattern:
  - PRE wrappers print syscall traces, declare register usage, validate pointer ranges, define memory read/write expectations for tools, enforce fd policy, sometimes emulate or short-circuit the syscall, and set scheduler flags such as `SfMayBlock`, `SfPollAfter`, and `SfNoWriteResult`.
  - POST wrappers mark kernel-written buffers defined and update Valgrind state such as fd tracking, thread names, memory mappings, signal masks, or IPC mappings.
- `sys_spawn` is heavily emulated before issuing the native syscall:
  - Validates `kspawn_attr_t`, file actions, path, and compact Solaris argenv format.
  - Splits argenv into argv/envp arrays, optionally rewrites them to invoke the Valgrind launcher, removes Valgrind preload environment, reconstructs argenv, and merges signal disposition/mask state into spawn attributes.
- `sys_execve` performs extensive preflight because failure after state mutation is unrecoverable:
  - Handles filename or fd-based exec, checks argv/envp, validates executable and setuid policy, tears down gdbserver, nukes other threads, rewrites argv/envp when tracing children, installs real signal dispositions/mask, then calls native `execve`.
  - If native exec fails after this point, Valgrind prints diagnostics and exits with code 101.
- `sys_forksys` handles fork and vfork-like subcodes:
  - Rejects forkall.
  - For vfork, translates to fork plus a pipe handshake via `VG_(vfork_fildes_addr)`.
  - Runs atfork pre/parent/child handlers and optionally discovers a DTrace scratch mapping in the child.
- `sys_lwp_create` creates a Valgrind `ThreadState`, allocates a Valgrind stack, copies parent guest state, informs the tool with `pre_thread_ll_create`, restores the user-provided context into the child, builds a start context, and calls native `lwp_create`.
- `sys_getsetcontext` emulates get/set context variants in-process:
  - `GETCONTEXT` calls `VG_(save_context)` and returns success.
  - `SETCONTEXT` with NULL requests thread exit; otherwise restores state, suppresses result writeback, polls for signals, and checks signal-frame return.
  - `GETUSTACK` and `SETUSTACK` read/write the cached ustack pointer; `SETUSTACK` can finalize a new thread's stack and trigger `pre_thread_first_insn`.
- `sys_mmapobj` does not call the kernel for interpreted mappings. It parses ELF headers/program headers and maps file/BSS segments using the address-space manager so mappings land in Valgrind-friendly address ranges.

## State and Data Mutations

- `VG_(threads)[tid].os_state` is central:
  - `lwpid`, `threadgroup`, `parent`, `daemon_thread`, `exitcode`, `schedctl_data`, `valgrind_stack_base`, `valgrind_stack_init_SP`, `ustack`, `stk_id`, `oldcontext`, and x86 `thrptr` are all read or updated in this chunk.
- Thread status transitions:
  - `VgTs_Init` to runnable scheduler execution in `thread_wrapper`.
  - Exiting threads become `VgTs_Zombie` via `VG_(exit_thread)` and finally `VgTs_Empty` immediately before native `lwp_exit`.
  - Failed `lwp_create` returns the child slot to `VgTs_Empty`.
- Signal state:
  - `tst->sig_mask` and `tmp_sig_mask` are inherited on LWP creation.
  - `sys_sigprocmask`, `sys_lwp_sigmask`, `sys_sigaction`, `sys_sigsuspend`, `sys_sigresend`, `sys_sigsendsys`, and LWP signal wrappers integrate client-visible signal state with Valgrind's signal machinery.
  - `sys_sigresend` temporarily substitutes a static block-all mask, saves the requested mask in `ARG4`, and applies it in POST.
- Stack state:
  - Client stacks are registered/changed/deregistered with `VG_(register_stack)`, `VG_(change_stack)`, and `VG_(deregister_stack)`.
  - Main-thread oversized or zero-size stack requests are clamped to `VG_(clstk_max_size)`.
  - `restore_context` can mark old stack ranges dead after stack pointer movement.
- Brk/data state:
  - `brk_segment_established` gates initial data segment creation.
  - `VG_(brk_base)` and `VG_(brk_limit)` define Solaris brk bounds; `sys_brk` expands by adding anonymous pages and moving the reservation, shrinks lazily by zeroing and marking dead memory.
- Address-space/tool state:
  - Mappings are announced via `ML_(notify_core_and_tool_of_mmap)`, `ML_(notify_core_and_tool_of_munmap)`, `VG_TRACK(new_mem_*)`, `VG_TRACK(die_mem_*)`, and `VG_(di_notify_mmap)`.
  - `clean_schedctl_data` clears cached schedctl addresses after fork in the child and notifies aspacemgr if those pages still exist.
- File descriptor state:
  - Open-like wrappers use `POST_newFd_RES`, `ML_(fd_allowed)`, `ML_(fd_at_check_allowed)`, and fd tracking helpers.
  - `sys_close` revokes door records before/around generic close handling.
  - Pipe/fcntl dup/open/mknod wrappers close disallowed fds and convert success into `EMFILE` when Valgrind fd policy rejects them.
- Door state:
  - The global `doors_recorded` linked list and `nr_doors_recorded` counter are updated on door record create/revoke and fattach detection through namefs mount handling.
- Thread names:
  - `sys_lwp_name` POST for set-name reallocates `tst->thread_name` from the user-provided name.

## Dependencies

- Core Valgrind headers and subsystems:
  - Thread state, scheduler, Big Lock, syscall wrapper macros, signal machinery, stack registry, gdbserver, aspacemgr, debuginfo, fd tracking, tool instrumentation callbacks, and client state.
- Solaris VKI types/constants:
  - `vki_ucontext_t`, `vki_stack_t`, `vki_sigset_t`, `vki_sigaction_*`, `vki_stat`, `vki_statvfs`, SysV IPC structures, STREAMS structures, LWP mutex/cond/sema structures, ELF headers, mmapobj result structures, priocntl structures, and many `VKI_*` constants.
- Generic syswrap helpers:
  - Shared implementations for close, mmap, shm attach/detach, semaphore operations, argv/envp checking, unknown ioctl handling, fd validation, signal killing, and exec checking.
- Platform-specific architecture helpers:
  - x86 Solaris GDT setup/cleanup/update and inline `int $0x91` syscall path.
  - amd64 Solaris FS base handling and inline `syscall` path.
  - `ML_(save_machine_context)`, `ML_(restore_machine_context)`, and `ML_(setup_start_thread_context)` must match the ABI details implied by context and LWP creation.
- Native syscall and libc-like helpers:
  - Direct native calls through `VG_(do_syscall*)`, `VG_(open)`, `VG_(pread)`, `VG_(pwrite)`, `VG_(dup)`, `VG_(pipe)`, `VG_(safe_fd)`, `VG_(fstat)`, `VG_(resolve_filename)`, `VG_(sigaction)`, `VG_(sigprocmask)`, and related wrappers.
- Conditional build symbols heavily shape coverage:
  - Examples include `SOLARIS_SPAWN_SYSCALL`, `SOLARIS_OLD_SYSCALLS`, `SOLARIS_FREALPATHAT_SYSCALL`, `SOLARIS_PROC_CMDLINE`, `SOLARIS_SHM_NEW`, `SOLARIS_LWP_NAME_SYSCALL`, `SOLARIS_UTIMESYS_SYSCALL`, `SOLARIS_UTIMENSAT_SYSCALL`, `SOLARIS_UUIDSYS_SYSCALL`, `SOLARIS_GETRANDOM_SYSCALL`, `SOLARIS_MODCTL_MODNVL`, `SOLARIS_LWP_SIGQUEUE_SYSCALL`, `VGP_x86_solaris`, and `VGP_amd64_solaris`.

## Wrapper Coverage Highlights

- `/proc` virtualization:
  - `handle_auxv_open` redirects `/proc/<pid>/auxv` and `/proc/self/auxv` to a cloned Valgrind auxv fd and rejects write opens.
  - `handle_psinfo_open` opens real psinfo, patches command/name/argc/argv fields, writes the fake psinfo fd, and returns a duplicate.
  - Optional `handle_cmdline_open` returns the startup fake cmdline fd.
  - `sys_readlinkat` fakes `/proc/<pid>/path/a.out` and `/proc/self/path/a.out` to `VG_(resolved_exename)`.
- Filesystem/path wrappers:
  - `linkat`, `symlinkat`, `faccessat`, `mknodat`, `fchownat`, `renameat`, `unlinkat`, `fstatat`, `openat`, `fchmodat`, `mkdirat`, `utimensat`, and `utimesys` carefully cast Solaris fd arguments to 32-bit `Int` on 64-bit builds and use at-fd validation that ignores fds for absolute paths.
- IPC wrappers:
  - `shmsys` handles attach/control/detach/get/ids and optional newer Solaris OSM/advice variants with generic shm helpers.
  - `semsys` handles control/get/op/ids/timedop with generic sem helpers.
- ioctl:
  - Covers selected pool, mount, tty, STREAMS, socket interface, filio, crypto, dtrace, and devinfo commands; unknown commands fall back to `ML_(PRE_unknown_ioctl)`.
  - Several ioctl paths intentionally use field-level reads/writes to avoid marking output lengths as input.
- STREAMS:
  - `getmsg`, `putmsg`, `getpmsg`, and `putpmsg` inspect nested `strbuf` fields and mark pointed-to buffers according to maxlen/len.
- Scheduling/privilege/system:
  - `tasksys`, `privsys`, `ucredsys`, `sysfs`, `systeminfo`, `sysconfig`, `priocntlsys`, `modctl`, and optional `system_stats` are decoded by subcommand/opcode.
- LWP:
  - Thread creation, exit, suspend/continue, self, private TLS pointer, signal masks, waits, semaphores, mutex wakeups, condition waits/signals/broadcasts, and signal queue/kill are wrapped with tool memory annotations and scheduler flags.

## Risks and Edge Cases

- The file contains many `VG_(unimplemented)` exits for unsupported Solaris subcommands, flags, object formats, priocntl classes/keys, module operations, forkall, and some TLS bases. These are intentional hard stops but are compatibility risks.
- `sys_execve` admits it cannot recover after native `execve` failure once state has been mutated. Preflight checks reduce but do not eliminate this risk.
- `sys_spawn` has complex manual reconstruction of Solaris compact argenv format and attribute blocks. Offset/size mistakes would corrupt child argv/envp or file actions. There is also an apparent macro undef typo: `COPY_STRING_TO_ARGENV` is defined, but the code undefines `COPY_STRING_TOARGENV`.
- `sys_brk` relies on non-page-aligned `VG_(brk_base)` fixups, a trailing reservation segment, and lazy shrink zeroing. Any divergence from aspacemgr assumptions could expose stale initialized memory or break heap growth.
- `mmapobj_process_phdrs` temporarily lowers `VG_(clo_sanity_level)` because it maps multiple segments. Errors during partial mapping attempt cleanup, but the cleanup loop and mapping sizes rely on populated result entries and program-header order.
- `mmapobj_process_phdrs` supports only ELF `ET_EXEC`/`ET_DYN`, normal `e_phnum`, power-of-two alignment, non-overlapping load segments, and `MMOBJ_INTERPRET` without padding. Unsupported objects return `ENOTSUP` or abort as unimplemented.
- Several POST handlers compute written string sizes with `VG_(strlen)` on kernel-filled pointers. This is normal in Valgrind wrappers but assumes successful syscall output is well-formed and dereferenceable.
- Some memory annotations are explicitly pessimistic or optimistic:
  - `priocntlsys` notes full `pcparms_t` read/write is not always accurate.
  - `privsys(GETIMPLINFO)` marks the entire requested buffer as written because the true kernel output size is not readily known.
  - `ioctl(DINFOUSRLD)` comments that the PRE write size is unknown, while POST marks `RES` bytes.
- `sys_sigsendsys` appears to validate `ARG1` with `ML_(client_signal_OK)` even though the signal argument is `ARG2`; this may be a bug or macro/ABI subtlety requiring cross-check.
- `sys_lwp_private` stores the TLS pointer in an `int thrptr` local even though the source is address-sized on amd64. This merits cross-architecture review.
- Several wrappers set `SfMayBlock` broadly to keep scheduler behavior safe; misuse or omission around signal delivery can lead to incorrect `VgTs_WaitSys` state and async signal handling problems.
- Door tracking is a shared global list with no local locking in these helpers. Correctness depends on syscall wrapper execution under Valgrind's normal thread serialization.

## Unresolved Cross-Chunk References

- `PRE(sys_getpagesizes)` begins at the end of this chunk and is incomplete. Its POST wrapper and behavior must be researched in the next chunk.
- Later door syscall wrappers (`sys_door`) and repository-door memory hooks are only referenced indirectly through the door tracking structures here; complete door_call/door_return behavior is outside this chunk.
- The syscall table and fasttrap table are outside this range, so the exact registration of wrappers implemented here is unresolved in this chunk.
- Socket wrappers, zone/pset/port/poll/acl/audit/timer/facl/schedctl and many later Solaris wrappers are declared here but implemented after line 7532.
- Architecture-specific helpers declared elsewhere are required to understand exact register effects:
  - `ML_(save_machine_context)`, `ML_(restore_machine_context)`, `ML_(setup_start_thread_context)`, `ML_(setup_gdt)`, `ML_(update_gdt_lwpgs)`, and `ML_(cleanup_gdt)`.
- Generic syswrap helpers supply important behavior not visible here:
  - fd tracking, generic close, generic mmap, shm/sem helpers, signal helpers, argv/envp scanning, exec preflight, and mmap notify helpers.
- Startup initialization of fake proc fds (`VG_(cl_auxv_fd)`, `VG_(cl_psinfo_fd)`, optional `VG_(cl_cmdline_fd)`), `VG_(brk_base)`, `VG_(brk_limit)`, launcher paths, and vfork handshake storage comes from other source files.
