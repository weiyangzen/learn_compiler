## `sources/systemtap/testsuite/systemtap.syscall/prctl.c`
Purpose: broad syscall decoder coverage for `prctl(2)` options, mostly validating SystemTap’s symbolic rendering against many kernel- and arch-specific subcommands. Important symbols are the large set of `PR_*`, `SECBIT_*`, capability constants, and the `#ifdef`/kernel-version guards that keep compilation aligned with header availability.  
Dependencies/integration: glibc `prctl`, Linux `prctl.h`, `capability.h`, and sometimes `securebits.h`; `//staptest//` comments define expected trace output. Risks/study notes: stateful operations can mutate process attributes (`NO_NEW_PRIVS`, names, timerslack, securebits), many commands intentionally fail or vary by architecture, and the file documents header skew problems such as RHEL6 missing `securebits.h`.

## `sources/systemtap/testsuite/systemtap.syscall/pread.c`
Purpose: exercises `pread`/`pread64` decoding with normal, invalid-fd, bad-pointer, negative-size, and extreme-offset cases. Configuration macros force large-file and older glibc compatibility modes (`_FILE_OFFSET_BITS 64`, `_LARGEFILE64_SOURCE`, `_ISOC99_SOURCE`).  
Dependencies/integration: regular file setup via `open`/`write`/`close`, plus `mlockall` to reduce paging noise in tracing. Risks/study notes: `loff_t res`, `buf1/2/3`, and string macros are unused test scaffolding; offset formatting and `size_t` sign-extension are the main ABI details under test.

## `sources/systemtap/testsuite/systemtap.syscall/preadv.c`
Purpose: coverage for `preadv` and raw-syscall `preadv2`, including iovec edge cases, bad offsets, bad flags, and directory reads. Important symbols are `__NR_preadv`, `__NR_preadv2`, `RWF_HIPRI`, and the `LO_HI_LONG` macro that splits 64-bit offsets for syscall ABI portability.  
Dependencies/integration: uses `syscall()` instead of libc for `preadv2`, and `staptest` patterns tolerate arch differences such as `EFAULT` vs `0` on compat ABIs. Risks/study notes: the offset-splitting macro is binary-tooling relevant, and the test explicitly codifies that some kernels or compat paths behave differently for invalid `iov_base`.

## `sources/systemtap/testsuite/systemtap.syscall/prlimit.c`
Purpose: isolated `prlimit64` test because `_FILE_OFFSET_BITS=64` causes glibc to rewrite `getrlimit`/`setrlimit` calls to `prlimit64`. Important configuration is `__GLIBC_PREREQ(2, 13)` gating libc support.  
Dependencies/integration: uses `struct rlimit` round-trip on `RLIMIT_CPU` and then invalid pid/resource/pointer cases to validate decoder output. Risks/study notes: this is as much a libc ABI test as a kernel syscall test; negative resource `-1` is expected to print as `RLIM_INFINITY`.

## `sources/systemtap/testsuite/systemtap.syscall/process_vm.c`
Purpose: tests `process_vm_readv` and `process_vm_writev` by forking a child with a live global buffer and then performing cross-process memory transfers. Important symbols are `child_buffer`, `local`/`remote` iovecs, and the glibc-version gate `__GLIBC_PREREQ(2, 15)`.  
Dependencies/integration: relies on `fork`, `alarm`, `sleep`, `kill`, and `waitpid`; it validates both successful transfer sizes and argument rendering for invalid pid/iovec/count/flags cases. Risks/study notes: this is stateful and timing-sensitive, and global-variable addressing across processes is the core integration trick.

## `sources/systemtap/testsuite/systemtap.syscall/ptrace.c`
Purpose: comprehensive `ptrace` decoder stress test spanning generic, modern, and arch-specific requests plus many header-compatibility workarounds. Important symbols include the `PT_*` to `PTRACE_*` alias fixes, s390 conflict workaround for `PTRACE_GETREGS`, large `regbuf`, `iov`, and optional `ptrace_area`/`ptrace_peeksiginfo_args`.  
Dependencies/integration: child calls `PTRACE_TRACEME`, parent waits, continues child, then intentionally issues mostly failing requests against the unreaped dead child to observe argument formatting instead of semantics. Risks/study notes: this file is heavily ABI-sensitive, contains multiple architecture/header hacks, and is valuable for understanding how SystemTap maps enum-like request numbers to symbolic names.

## `sources/systemtap/testsuite/systemtap.syscall/pwrite.c`
Purpose: mirrors `pread.c` for `pwrite`/`pwrite64`, focusing on buffer/size/offset formatting rather than file contents. Large-file feature macros and `mlockall` again stabilize libc/syscall selection and tracing.  
Dependencies/integration: creates a test file, performs valid and invalid writes, then closes. Risks/study notes: several locals are unused scaffolding; negative count is tested carefully because `size_t` prints as max unsigned.

## `sources/systemtap/testsuite/systemtap.syscall/pwritev.c`
Purpose: vector-write coverage for `pwritev` and raw `pwritev2`, including invalid `iov_len`, invalid vector count, zero-count success, offset formatting, and flags rendering. Important symbols are `__pwritev2`, `LO_HI_LONG`, and `RWF_HIPRI`.  
Dependencies/integration: direct syscall path bypasses glibc for `pwritev2`, ensuring the tracer sees the intended ABI. Risks/study notes: like `preadv.c`, compat/flag decoding is the main study area, not data verification.

## `sources/systemtap/testsuite/systemtap.syscall/quotactl.c`
Purpose: exercises `quotactl` command decoding across quota enable/disable, get/set quota, info, format, and sync commands, with expected failures because test environments are usually non-root and quota-disabled. Important symbols are `QCMD`, `USRQUOTA`, `struct dqblk`, `struct dqinfo`, and fallback `QFMT_VFS_V0`.  
Dependencies/integration: uses `mlockall` and `getuid`, but never provisions a real quota-capable filesystem; success is not expected. Risks/study notes: output structure pretty-printing is central here, and the file documents why failure paths are acceptable and still useful for decoder coverage.

## `sources/systemtap/testsuite/systemtap.syscall/readahead.c`
Purpose: validates `readahead` argument decoding, especially 64-bit offset/count handling and historical glibc quirks. Important gating is the PowerPC/glibc `<2.8` workaround because older wrappers reordered or omitted arguments.  
Dependencies/integration: uses `mkstemp` to obtain a file descriptor, then issues mostly no-op or invalid calls before cleanup. Risks/study notes: this is primarily an ABI compatibility test, not a filesystem-behavior test.

## `sources/systemtap/testsuite/systemtap.syscall/readdir.c`
Purpose: covers legacy `readdir`/`old_readdir` syscall tracing by calling `syscall(__NR_readdir)` directly when the syscall exists. Important symbols are `__NR_readdir`, `__readdir`, and the fallback `main` that returns 0 when unsupported.  
Dependencies/integration: opens `"."`, allocates a fixed buffer, and probes normal and invalid argument cases. Risks/study notes: this file explicitly acknowledges that on some platforms the syscall is absent or implemented as `ni_syscall`, so decoder output rather than semantic success is the target.

## `sources/systemtap/testsuite/systemtap.syscall/readv.c`
Purpose: basic `readv` decoder test with normal reads, invalid lengths, invalid buffers, bad fd, bad `iovcnt`, and directory `EISDIR`. Important symbols are the three-entry `rd_iovec` and `mlockall`.  
Dependencies/integration: creates a file filled with `'B'`, reopens it readonly, then issues calls against both file and directory descriptors. Risks/study notes: the test explicitly encodes compat-ABI variation for invalid `iov_base`, which matters when validating trace expectations across architectures.

## `sources/systemtap/testsuite/systemtap.syscall/readwrite.c`
Purpose: canonical coverage for plain `read` and `write` with success cases plus invalid fd/pointer/size paths. Important configuration is modest: `_BSD_SOURCE`, `_DEFAULT_SOURCE`, and `mlockall`.  
Dependencies/integration: writes two strings to a temp file, then reopens and reads them back with fixed lengths. Risks/study notes: unused locals indicate this file was likely templated from vectored/positioned I/O tests; the real value is baseline decoder coverage for the most common syscalls.

## `sources/systemtap/testsuite/systemtap.syscall/reboot.c`
Purpose: minimal coverage for `reboot` command decoding with CAD on/off and invalid command values. Important symbols are `RB_ENABLE_CAD`, `RB_DISABLE_CAD`, and Linux reboot magic translation via libc/kernel headers.  
Dependencies/integration: no setup beyond includes. Risks/study notes: return values are intentionally ignored because privilege level may vary, so the trace string is the true assertion.

## `sources/systemtap/testsuite/systemtap.syscall/recv.c`
Purpose: covers `recv`, while explicitly accepting libc substitution with `recvfrom` on some platforms. Important symbols are the simple TCP server helpers (`start_server`, `do_child`), `MSG_DONTWAIT`, and `select` waits that make `EFAULT` observable.  
Dependencies/integration: forks a local server, exercises bad-fd and non-socket cases, then valid socket reads and invalid flags/length cases before killing the child. Risks/study notes: network timing and libc wrapper substitution are the main integration considerations.

## `sources/systemtap/testsuite/systemtap.syscall/recvfrom.c`
Purpose: extends socket receive coverage to explicit address and address-length arguments, using a local TCP server and repeated reconnects. Important symbols are the `from` sockaddr, `fromlen`, and multiple bad-pointer tests for source-address, length pointer, and data buffer.  
Dependencies/integration: same accept/write server pattern as `recv.c`, with `mlockall` added. Risks/study notes: several cases consume data even when address pointers are bad, so the file focuses on expected trace formatting and errno variability rather than protocol correctness.

## `sources/systemtap/testsuite/systemtap.syscall/recvmmsg.c`
Purpose: covers `recvmmsg` batching semantics, timeout argument rendering, and Unix-domain/TCP interactions. Important symbols are `struct mmsghdr msgs[2]`, `iov[2]`, `struct timespec tim`, and the helper `sender()` that uses `sendmsg()` twice because `sendmmsg()` may be unavailable.  
Dependencies/integration: dual-socket child server handles both TCP and Unix sockets; tests include glibc-version skips for known wrapper segfaults and compat skips for invalid timespec handling. Risks/study notes: this file is rich in environment-specific caveats, making it useful for studying wrapper bugs and tracer resilience more than syscall semantics.

## `sources/systemtap/testsuite/systemtap.syscall/recvmsg.c`
Purpose: tests `recvmsg` with a prepared `msghdr`, including bad fd, non-socket, invalid pointer, invalid flags, and successful Unix-socket message receipt. Important symbols are `msgdat`, `iov`, and the child `sender()` that emits a single `sendmsg`.  
Dependencies/integration: shares the dual-server design with `recvmmsg.c`, including glibc `<2.23` guard for bad-`msghdr` tests. Risks/study notes: focus on decoder output for `msghdr` pointers and flags, not ancillary data or complex control messages.

## `sources/systemtap/testsuite/systemtap.syscall/remap_file_pages.c`
Purpose: exercises obsolete `remap_file_pages` with one nominal call and several boundary cases for address, size, prot, pgoff, and flags. Important symbols are the mmap’d `data`, page size from `sysconf`, and `MAP_SHARED`/`PROT_NONE`.  
Dependencies/integration: creates a small file, mmaps it, calls `remap_file_pages`, then unlinks. Risks/study notes: file size is smaller than `pgsz`, so semantic success is secondary; this is mainly about argument decoding for a niche memory-management syscall.

## `sources/systemtap/testsuite/systemtap.syscall/rename.c`
Purpose: broad coverage for `rename`, `renameat`, and raw-syscall `renameat2`, including normal renames, cross-type errors, non-empty dirs, subtree renames, bad pointers, and flag decoding. Important symbols are `GLIBC_SUPPORT`, `SYS_renameat2`, and flags like `RENAME_NOREPLACE`/`RENAME_EXCHANGE`.  
Dependencies/integration: builds a small directory/file fixture and accepts `ni_syscall` on kernels lacking `renameat2`. Risks/study notes: this is a good study file for libc-vs-syscall fallback behavior and for filesystem-dependent semantics around `RENAME_EXCHANGE`.

## `sources/systemtap/testsuite/systemtap.syscall/restart_syscall.c`
Purpose: trivial direct call to `restart_syscall` for decoder presence. Dependency is only `syscall(__NR_restart_syscall)`.  
Integration/risk notes: semantics are minimal and platform support may vary; this exists purely to ensure SystemTap can symbolize the syscall name and arity.

## `sources/systemtap/testsuite/systemtap.syscall/robust_list.c`
Purpose: covers raw `get_robust_list` and `set_robust_list`, using the current thread’s robust-futex list head and length. Important symbols are `struct robust_list_head`, thin syscall wrappers, and negative-pointer/size tests.  
Dependencies/integration: relies on Linux futex header definitions rather than libc wrappers. Risks/study notes: this is ABI-facing kernel-thread state, so pointer-size rendering and unsigned length formatting are the key areas.

## `sources/systemtap/testsuite/systemtap.syscall/rt_signal.c`
Purpose: extensive real-time signal syscall coverage for `rt_sigprocmask`, `rt_sigaction`, `rt_sigpending`, `rt_sigqueueinfo`, `rt_tgsigqueueinfo`, `rt_sigsuspend`, and `rt_sigtimedwait`. Important symbols are custom wrappers, many signal-set manipulations, glibc/kernel-version guards, and explicit skips for known kernel or compat crashes.  
Dependencies/integration: uses `mlockall`, `alarm`, `sigaction`, and constructed `siginfo_t` values to generate meaningful traces. Risks/study notes: this file is highly architecture- and libc-sensitive; it doubles as documentation of unsafe test combinations on s390 and x86_64 compat.

## `sources/systemtap/testsuite/systemtap.syscall/sched.c`
Purpose: baseline coverage for scheduler parameter and priority queries plus `sched_yield`. Important symbols are `struct sched_param` and policy constants `SCHED_OTHER/BATCH/IDLE/FIFO/RR`.  
Dependencies/integration: pure libc calls, no setup. Risks/study notes: good reference for how policy constants are symbolized and how invalid pid/policy/pointer cases are expected to print.

## `sources/systemtap/testsuite/systemtap.syscall/sched_attr.c`
Purpose: raw-syscall coverage for Linux `sched_getattr`/`sched_setattr`, which may lack header support for `struct sched_attr`. Important symbols are `__NR_sched_getattr`, `__NR_sched_setattr`, and the deliberate use of `memalign` plus an opaque buffer instead of a typed struct.  
Dependencies/integration: tests both success and invalid pid/pointer/size/flags paths, tolerating `ni_syscall` when unsupported. Risks/study notes: the manual buffer approach is ABI-relevant and shows how the tests avoid depending on newer kernel headers.

## `sources/systemtap/testsuite/systemtap.syscall/sched_getaffinity.c`
Purpose: decoder coverage for `sched_getaffinity`, including libc-mangled size handling via direct `syscall`. Important symbols are `cpu_set_t mask` and `__NR_sched_getaffinity`.  
Dependencies/integration: success case, invalid pid, oversized cpusetsize, and bad mask pointer. Risks/study notes: explicit raw syscall for `(size_t)-1` demonstrates where libc wrappers sanitize arguments.

## `sources/systemtap/testsuite/systemtap.syscall/sched_getscheduler.c`
Purpose: minimal `sched_getscheduler` coverage with current process, invalid pid, and nonexistent pid. Important outputs are expected `EINVAL` vs `ESRCH`.  
Dependencies/integration: none beyond libc. Study note: useful as a simple errno-disambiguation test.

## `sources/systemtap/testsuite/systemtap.syscall/sched_rr_get_interval.c`
Purpose: tests `sched_rr_get_interval` for current pid, invalid pid, nonexistent pid, and bad timespec pointer on safe ABIs. Important symbols are `struct timespec tp` and the compat skip for x86_64 32-on-64 segfaults.  
Dependencies/integration: none beyond libc. Risks/study notes: another example where wrapper behavior on compat ABIs constrains negative testing.

## `sources/systemtap/testsuite/systemtap.syscall/sched_setaffinity.c`
Purpose: covers `sched_setaffinity` and demonstrates wrapper bypass for malformed size and pointer arguments. Important symbols are custom `__sched_setaffinity` and initial `sched_getaffinity` to seed a valid mask.  
Dependencies/integration: pure scheduler syscalls. Risks/study notes: this file primarily documents libc argument-mangling behavior.

## `sources/systemtap/testsuite/systemtap.syscall/sched_setscheduler.c`
Purpose: coverage for `sched_setscheduler`, including invalid pid, reset-on-fork flag, invalid policy, and bad pointer cases. Important symbols are `SCHED_RESET_ON_FORK` and `struct sched_param`.  
Dependencies/integration: no setup. Risks/study notes: current-process calls may succeed or fail depending on privilege and current scheduler policy, so some expectations are deliberately non-strict.

## `sources/systemtap/testsuite/systemtap.syscall/seccomp.c`
Purpose: raw `seccomp` syscall coverage, with a minimal allow-all BPF program for `SECCOMP_SET_MODE_FILTER`. Important symbols are `struct sock_filter filter[]`, `struct sock_fprog prog`, fallback definition of `SECCOMP_SET_MODE_FILTER`, and the `__seccomp` wrapper.  
Dependencies/integration: depends on Linux seccomp/filter/audit headers, not libc wrappers; may hit `ni_syscall` on unsupported kernels. Risks/study notes: installing a filter is stateful, but this filter permits everything, minimizing interference while still testing argument decoding.

## `sources/systemtap/testsuite/systemtap.syscall/select.c`
Purpose: covers both libc `select` and kernel `pselect6/pselect7` behavior, with many invalid fdset/timeout cases and glibc-version guards around crashing wrapper paths. Important symbols are `fd_set rfds`, `struct timeval tv`, `struct timespec tim`, and `sigset_t sigs`.  
Dependencies/integration: on some architectures the observable syscall is really `pselect6`; the `staptest` regexes accept both. Risks/study notes: this file is mostly about wrapper/kernel translation and timeout formatting, not readiness semantics.

## `sources/systemtap/testsuite/systemtap.syscall/semctl.c`
Purpose: extensive SysV semaphore control coverage across `IPC_STAT`, `IPC_SET`, info queries, `GETALL`, `GETNCNT`, `GETVAL`, `SETALL`, `SETVAL`, and cleanup. Important symbols are custom `union semun`, `struct semid_ds`, `struct seminfo`, and `sem_array`.  
Dependencies/integration: allocates a key with `ftok`, creates a semaphore set with `semget`, then manipulates and deletes it. Risks/study notes: a few commands are omitted, and several tests are gated to avoid compat ABI crashes; this is primarily about command-name and fourth-argument decoding.

## `sources/systemtap/testsuite/systemtap.syscall/semget.c`
Purpose: narrower SysV semaphore creation/removal coverage for `semget`, including `IPC_PRIVATE`, negative key/count/mode cases, and cleanup with `semctl(..., IPC_RMID)`. Important symbols are again `ftok`-derived keys and permissive mode flags.  
Dependencies/integration: depends on functioning SysV IPC in the test environment. Risks/study notes: negative inputs often still produce kernel-assigned objects depending on type coercion, so traces matter more than syscall success.

## `sources/systemtap/testsuite/systemtap.syscall/semop.c`
Purpose: covers `semop` and `semtimedop`, including the fact that libc may implement `semop` via `semtimedop(..., NULL)`. Important symbols are `struct sembuf sops[10]`, `struct timespec ts`, and the `staptest` patterns that allow either syscall name.  
Dependencies/integration: creates semaphore sets, performs increments, tests timeout formatting, then runs invalid fd/pointer/count/timespec cases. Risks/study notes: wrapper substitution and compat-timespec crashes are the key gotchas.

## `sources/systemtap/testsuite/systemtap.syscall/send.c`
Purpose: send-side analogue of `recv.c`, accepting libc substitution with `sendto` and testing bad-fd, non-socket, invalid buffer, invalid length, valid stream send, and odd flags. Important symbols are `signal(SIGPIPE, SIG_IGN)` and the simple TCP drain server.  
Dependencies/integration: uses both datagram and stream sockets to provoke different errno paths. Risks/study notes: trace expectations allow partial variability for invalid flags because kernels stringify flag bitmasks differently.

## `sources/systemtap/testsuite/systemtap.syscall/sendfile.c`
Purpose: covers `sendfile`/`sendfile64` with a small file-to-file transfer plus invalid fd, invalid offset pointer, and huge count cases. Important symbols are `off_t offset`, fixed `buff[22]`, and comments about older kernels requiring socket output.  
Dependencies/integration: creates source and destination files and cleans them up. Risks/study notes: success vs `EINVAL` for file output is kernel-version dependent, so the test mostly locks down argument rendering.

## `sources/systemtap/testsuite/systemtap.syscall/sendmmsg.c`
Purpose: raw-syscall `sendmmsg` coverage because glibc may rewrite it to `sendmsg`. Important symbols are `sys_sendmmsg`, `struct mmsghdr msgs[2]`, paired `iovec`s, and the TCP drain server.  
Dependencies/integration: tests bad-fd, non-socket, unconnected datagram, bad pointer, invalid flags, huge vector count, and successful multi-message send. Risks/study notes: this is another wrapper-bypass file where observing the exact syscall matters more than message delivery.

## `sources/systemtap/testsuite/systemtap.syscall/sendmsg.c`
Purpose: exercises `sendmsg` with bad fd, non-socket, unsupported `MSG_OOB` on UDP, bad `msghdr` pointer, invalid flags, and successful stream send. Important symbols are `struct msghdr msgdat` and one-entry `iovec`.  
Dependencies/integration: uses the standard local TCP server. Risks/study notes: glibc `<2.23` guard again avoids a wrapper-induced segfault for invalid `msghdr`.

## `sources/systemtap/testsuite/systemtap.syscall/sendto.c`
Purpose: explicit-address send coverage for `sendto`, using datagram and stream sockets plus malformed buffer/address/address-length/flags cases. Important symbols are the local TCP server, `SIGPIPE` ignore, and repeated distinct fill characters to make trace strings obvious.  
Dependencies/integration: exercises both meaningful `EOPNOTSUPP` on UDP `MSG_OOB` and stream sends where destination address may be ignored. Risks/study notes: some invalid-address cases print synthesized sockaddr descriptions, so this is useful for studying formatter robustness.

## `sources/systemtap/testsuite/systemtap.syscall/set_tid_address.c`
Purpose: direct `set_tid_address` coverage, with negative-pointer, valid pointer, and null-pointer cases. Important detail is the comment that the runtime itself may already call this syscall, so the file orders its explicit tests to avoid trace confusion.  
Dependencies/integration: uses `syscall(__NR_set_tid_address)` directly. Risks/study notes: one of the simplest “syscall seen during process startup” disambiguation tests.

## `sources/systemtap/testsuite/systemtap.syscall/setgroups.c`
Purpose: tests `setgroups` (and compat path on non-64-bit systems) after seeding a valid group list from `getgroups`. Important symbols are `gidset[NGROUPS]` and optional direct `SYS_setgroups` calls.  
Dependencies/integration: depends on current supplementary groups and privilege model. Risks/study notes: failures/successes vary by permissions; the decoder’s treatment of count and pointer is the stable signal.

## `sources/systemtap/testsuite/systemtap.syscall/setitimer.c`
Purpose: simple `setitimer` coverage with normal `ITIMER_REAL`, invalid timer kind, and invalid input/output pointer cases on safe ABIs. Important symbols are `struct itimerval value, ovalue`.  
Dependencies/integration: pure libc call. Risks/study notes: compat timespec/timeval conversion bugs again constrain negative tests.

## `sources/systemtap/testsuite/systemtap.syscall/setns.c`
Purpose: raw `setns` coverage using the current process’s `/proc/<pid>/ns/pid` namespace file, plus invalid fd and invalid flag-mask tests. Important symbols are fallback `CLONE_NEWIPC` and `__NR_setns`; the whole file is skipped on s390 because of a documented kernel crash.  
Dependencies/integration: opens the namespace file dynamically with `sprintf`. Risks/study notes: joining namespaces is inherently stateful, but here it tries self-namespace joins to keep effects limited.

## `sources/systemtap/testsuite/systemtap.syscall/setpriority.c`
Purpose: tests `setpriority` for process/group/user scopes and invalid selector/id combinations. Important symbols are `PRIO_PROCESS`, `PRIO_PGRP`, and `PRIO_USER`.  
Dependencies/integration: no setup. Risks/study notes: lowering niceness may require privilege, so the negative-priority case is intentionally non-assertive on return value.

## `sources/systemtap/testsuite/systemtap.syscall/setsid.c`
Purpose: minimal `setsid` decoder coverage. No special symbols beyond the syscall itself.  
Integration/risk notes: behavior depends on whether the process is already a process-group leader, but trace visibility is the main concern.

## `sources/systemtap/testsuite/systemtap.syscall/setsockopt.c`
Purpose: tests `setsockopt` option-level/name/value decoding and error handling for bad fd, non-socket, bad pointer, huge optlen, invalid level/name combinations, and a valid `SO_OOBINLINE` set. Important symbols are `SOL_SOCKET`, `SO_OOBINLINE`, and a bound stream socket used as the valid target.  
Dependencies/integration: opens `/dev/null` for `ENOTSOCK` testing and calls `mlockall`. Risks/study notes: some kernels accept absurd `optlen`, so that case only checks argument display.

## `sources/systemtap/testsuite/systemtap.syscall/shmat.c`
Purpose: SysV shared-memory attach/detach coverage with `shmat`, `shmdt`, and cleanup via `shmctl`. Important symbols are a large fixed `shmget` size chosen to satisfy large page-size architectures and flags `SHM_RDONLY`, `SHM_REMAP`, `SHM_RND`.  
Dependencies/integration: uses `ftok`/`shmget` to create a segment, attaches twice, detaches, then tests invalid ids/pointers. Risks/study notes: some `//staptst//` comments appear misspelled relative to `staptest`, which may matter if generated tooling expects exact markers.

## `sources/systemtap/testsuite/systemtap.syscall/shmget.c`
Purpose: SysV shared-memory creation/control coverage for `shmget` and `shmctl`, including invalid sizes/flags/ids and cleanup. Important symbols are the same 64K-ish size rationale and `IPC_CREAT|IPC_EXCL|0600`.  
Dependencies/integration: uses `ftok` and explicit `IPC_RMID`. Risks/study notes: the file documents that compat `shmctl` negative-pointer testing can segfault, so only safe variants are kept.

## `sources/systemtap/testsuite/systemtap.syscall/shutdown.c`
Purpose: `shutdown` coverage for invalid fd, non-socket fd, unconnected socket, and invalid `how`. Important symbols are `SHUT_RD/WR/RDWR`.  
Dependencies/integration: `/dev/null` provides the non-socket case. Study note: this is a clean errno-mapping test.

## `sources/systemtap/testsuite/systemtap.syscall/sigaltstack.c`
Purpose: covers `sigaltstack` setup plus interaction with `rt_sigaction` and `rt_sigsuspend` using `SA_ONSTACK`. Important symbols are `GLIBC_SUPPORT`, allocated `stack_t ss`, and handler `sig_act_handler`.  
Dependencies/integration: sets a SIGALRM handler, arms an alarm, suspends until delivery, then tests bad pointers. Risks/study notes: demonstrates how alternate stack state shows up indirectly through signal-syscall traces.

## `sources/systemtap/testsuite/systemtap.syscall/sigmask.c`
Purpose: exercises obsolete `sgetmask`/`ssetmask` via raw syscalls when present. Important symbols are the thin wrappers and `sigmask(SIGUSR1)`.  
Dependencies/integration: saves the original mask and restores it. Risks/study notes: this is compatibility coverage for legacy ABIs only.

## `sources/systemtap/testsuite/systemtap.syscall/signal.c`
Purpose: legacy non-RT signal syscall coverage for `signal`, `sigprocmask`, `sigaction`, `tgkill`, `tkill`, `sigpending`, and old `sigsuspend`, all via direct syscalls to avoid glibc rewriting. Important symbols are many `SYS_*` wrappers, the `CONFIG_OLD_SIGSUSPEND3` arch switch, and handler `sig_act_handler`.  
Dependencies/integration: mixes direct syscalls with libc `alarm`; powerpc64-specific `ni_syscall` expectations are embedded. Risks/study notes: this file is a strong reference for how old signal ABIs differ from `rt_*` forms and why wrapper bypass is required.

## `sources/systemtap/testsuite/systemtap.syscall/signalfd.c`
Purpose: covers `signalfd`/`signalfd4`, creating and updating a signalfd with different masks and flags. Important symbols are `SFD_NONBLOCK`, `SFD_CLOEXEC`, and the evolving `sigset_t mask`.  
Dependencies/integration: compiled only if `__NR_signalfd` or `__NR_signalfd4` exists. Risks/study notes: success values are not deeply validated; the main value is flag rendering and syscall-name selection.

## `sources/systemtap/testsuite/systemtap.syscall/socket.c`
Purpose: baseline socket creation decoder coverage across domains, types, protocols, and flag-combined types. Important symbols are `PF_LOCAL`, `PF_INET`, `SOCK_*`, and protocol constants like `IPPROTO_TCP/UDP/ICMP`.  
Dependencies/integration: closes successful sockets immediately. Risks/study notes: especially useful for studying how invalid type/protocol combinations map to `EINVAL`, `EPROTONOSUPPORT`, and `ESOCKTNOSUPPORT`.

## `sources/systemtap/testsuite/systemtap.syscall/socketpair.c`
Purpose: `socketpair` coverage for supported Unix-domain pairs and unsupported/invalid domain-type-protocol-pointer combinations. Important symbols are `fds[2]` and optional `SOCK_CLOEXEC`/`SOCK_NONBLOCK`.  
Dependencies/integration: closes each successful pair. Risks/study notes: another clear decoder-format test for bitwise-combined socket types.

## `sources/systemtap/testsuite/systemtap.syscall/stat.c`
Purpose: broad file-status coverage for `getcwd`, `fstat`, `stat`, `lstat`, `fstatat`, `utime`, and `statx`, while accepting libc rewrites such as `stat` to `fstatat` and `utime` to newer timestamp syscalls on some architectures. Important symbols are `GLIBC_SUPPORT`, custom fallback `statx`, `struct stat sbuf`, `struct utimbuf ubuf`, and `mlockall`.  
Dependencies/integration: creates `"foobar"`, runs status/timestamp calls, and relies heavily on regex-based `staptest` alternatives for libc/kernel differences. Risks/study notes: this is one of the best files for understanding wrapper translation, timestamp formatting, and pointer-safety compromises on compat ABIs.

## `sources/systemtap/testsuite/systemtap.syscall/statfs.c`
Purpose: covers `ustat`, `statfs`, `fstatfs`, and explicit `statfs64`/`fstatfs64` wrappers, including deprecation handling for `ustat`. Important symbols are `__USTAT_NOT_DEPRECATED`, raw wrappers for `__ustat`, `__statfs64`, `__fstatfs64`, and both `statfs` struct variants.  
Dependencies/integration: creates a file, captures `st_dev`, and probes filesystem stat calls against that object. Risks/study notes: very ABI-focused; the wrappers exist specifically to bypass glibc’s transparent large-file redirection.

## `sources/systemtap/testsuite/systemtap.syscall/swap.c`
Purpose: `swapon`/`swapoff` decoder coverage using a nonexistent file so calls fail safely without requiring real swap setup. Important symbols are swap priority flag encodings (`SWAP_FLAG_PREFER`, `SWAP_FLAG_PRIO_SHIFT/MASK`, optional `SWAP_FLAG_DISCARD`) and `mlockall`.  
Dependencies/integration: none beyond syscall availability. Risks/study notes: file carefully explains why semantic success is undesirable here.

## `sources/systemtap/testsuite/systemtap.syscall/sync.c`
Purpose: covers `sync`, `fsync`, and `fdatasync` with a created file and invalid-fd cases. Important symbols are only the created `fd`.  
Dependencies/integration: straightforward file creation and close. Study note: baseline flush-syscall formatting.

## `sources/systemtap/testsuite/systemtap.syscall/sync_file_range.c`
Purpose: tests `sync_file_range` argument rendering for valid range sync and malformed fd/offset/nbytes/flags. Important symbols are `SYNC_FILE_RANGE_WRITE`, `WAIT_BEFORE`, `WAIT_AFTER`, and a sparse-ish file created by `lseek`.  
Dependencies/integration: uses a file with two written regions to make a nontrivial byte range. Risks/study notes: this is about 64-bit offset/count decoding and flag pretty-printing.

## `sources/systemtap/testsuite/systemtap.syscall/syncfs.c`
Purpose: adds `syncfs` coverage on top of ordinary `sync`, using direct `syscall(__NR_syncfs)` to avoid link issues. Important symbols are `mlockall` and test file descriptor `fd`.  
Dependencies/integration: creates a file, syncs its filesystem, tests invalid fd, and closes. Study note: another wrapper-bypass sanity test.

## `sources/systemtap/testsuite/systemtap.syscall/sysctl.c`
Purpose: deprecated `_sysctl` syscall coverage using `SYS__sysctl` when present. Important symbol is `struct __sysctl_args args`.  
Dependencies/integration: direct `syscall` only. Risks/study notes: because the syscall is deprecated and may disappear, this file is purely compatibility coverage.

## `sources/systemtap/testsuite/systemtap.syscall/sysfs.c`
Purpose: covers the old `sysfs` multiplexer syscall modes 1, 2, and 3 plus invalid selector/argument tests. Important symbols are buffer `buf[1024]` and `SYS_sysfs`.  
Dependencies/integration: uses `mlockall` and raw syscalls. Risks/study notes: another deprecated interface retained mainly for trace-decoder completeness.

## `sources/systemtap/testsuite/systemtap.syscall/sysinfo.c`
Purpose: simple `sysinfo` struct pretty-printing coverage plus bad pointer case. Important symbol is `struct sysinfo si`.  
Dependencies/integration: none. Study note: useful for validating structured output expansion in traces.

## `sources/systemtap/testsuite/systemtap.syscall/syslog.c`
Purpose: tests kernel log control syscall via libc wrapper `klogctl`, covering close, read-all, invalid type, bad buffer, and negative length. Important note is the wrapper naming mismatch (`syslog` syscall vs `syslog(3)`).  
Dependencies/integration: avoids blocking `READ` action, using `READ_ALL` instead. Risks/study notes: trace assertions focus on syscall multiplexer arguments, not log contents.

## `sources/systemtap/testsuite/systemtap.syscall/tee.c`
Purpose: combined coverage for `tee`, `splice`, and `vmsplice`, focusing on fd/pointer/count/flag decoding. Important symbols are `TEST_BLOCK_SIZE`, `pipe(pipes)`, and `struct iovec v` over a static buffer.  
Dependencies/integration: only `vmsplice` has a likely successful call; most others are intentionally degenerate. Risks/study notes: good ABI study file for pointer-vs-value arguments in zero-copy pipe syscalls.

## `sources/systemtap/testsuite/systemtap.syscall/thread_area.c`
Purpose: direct coverage for `get_thread_area`/`set_thread_area` when the syscalls exist, using `struct user_desc`. Important symbols are raw wrappers and `ud.entry_number = -1` to request allocation.  
Dependencies/integration: guarded by both syscall numbers and `<asm/ldt.h>`. Risks/study notes: largely x86-specific legacy TLS ABI coverage; `ni_syscall` is acceptable on unsupported kernels.

## `sources/systemtap/testsuite/systemtap.syscall/timer.c`
Purpose: tests POSIX timer syscalls both via raw `syscall` and libc wrappers: `timer_create`, `timer_gettime`, `timer_settime`, `timer_getoverrun`, and `timer_delete`. Important symbols are `timer_t tid`, `itimerspec val/oval`, and explicit invalid pointer/flag/id cases.  
Dependencies/integration: no signal delivery is actually required; the timer object is just created and queried. Risks/study notes: this file captures mixed wrapper/raw behavior and shows where errno may differ between `EINVAL` and `EFAULT`.

## `sources/systemtap/testsuite/systemtap.syscall/timerfd.c`
Purpose: coverage for `timerfd_create`, `timerfd_gettime`, and `timerfd_settime`, including invalid clockid/flags/fd/pointers. Important symbols are `TFD_NONBLOCK`, `TFD_TIMER_ABSTIME`, and `itimerspec` setup.  
Dependencies/integration: guarded by `__NR_timerfd_create`. Risks/study notes: includes compat-ABI skip for invalid `itimerspec` pointer because some wrappers segfault before reaching the kernel.

## `sources/systemtap/testsuite/systemtap.syscall/times.c`
Purpose: minimal `times` coverage showing structured `tms` output. Important symbol is `struct tms tms`.  
Dependencies/integration: none. Risks/study notes: bad-pointer coverage is disabled entirely because the wrapper dereferences the pointer first, which is itself a useful note about libc behavior.

## `sources/systemtap/testsuite/systemtap.syscall/trunc.c`
Purpose: covers `ftruncate`, `truncate`, and their large-file variants with normal, invalid-fd, invalid-path, negative-length, and large-64-bit-length cases. Important symbols are `_LARGEFILE64_SOURCE` and explicit `off64_t` constants.  
Dependencies/integration: creates a file, truncates via fd and path, then returns. Risks/study notes: this is mostly about length rendering across 32/64-bit ABIs.

## `sources/systemtap/testsuite/systemtap.syscall/uid.c`
Purpose: wide credential-syscall coverage for uid/gid getters, setters, fsuid/fsgid, and resuid/resgid families. Important symbols are the various `uid_t`/`gid_t` slots and the fact that `seteuid`/`setegid` are expected to appear as `setresuid`/`setresgid` in traces.  
Dependencies/integration: no environment setup; behavior depends heavily on privileges. Risks/study notes: tracer normalization across libc wrapper aliases is the central integration point.

## `sources/systemtap/testsuite/systemtap.syscall/uid16.c`
Purpose: compat-only coverage for obsolete 16-bit uid/gid syscalls, executed via raw `syscall(__NR_...)` on non-64-bit builds. Important symbols are the same credential families but without libc abstraction.  
Dependencies/integration: whole file is a no-op on 64-bit. Study note: this preserves trace support for old ABIs rather than modern semantics.

## `sources/systemtap/testsuite/systemtap.syscall/umask.c`
Purpose: simple `umask` formatting test over several octal values plus `-1`. Important behavior is symbolic/octal rendering of the mask.  
Dependencies/integration: none. Study note: this is a pure decoder pretty-print test.

## `sources/systemtap/testsuite/systemtap.syscall/uname.c`
Purpose: covers `uname`, `olduname`, and `oldolduname` by defining direct wrappers for whichever syscall numbers exist. Important symbols are the three different utsname structs from `<linux/utsname.h>`.  
Dependencies/integration: each variant is conditionally compiled and tested for bad pointers too. Risks/study notes: this is classic ABI/backward-compatibility coverage where multiple syscall numbers may map to conceptually the same operation.

## `sources/systemtap/testsuite/systemtap.syscall/unlink.c`
Purpose: covers `unlink` and `unlinkat`, while accepting libc rewriting of `unlink` to `unlinkat`. Important symbols are `GLIBC_SUPPORT`, `AT_FDCWD`, and `AT_REMOVEDIR`.  
Dependencies/integration: creates temp files, removes them, then exercises repeated delete, null path, directory path, empty string, bad dirfd, and bad flags. Risks/study notes: good example of syscall aliasing plus path-error differentiation.

## `sources/systemtap/testsuite/systemtap.syscall/unshare.c`
Purpose: minimal coverage for `unshare`, with one valid flag (`CLONE_FILES`) and one all-bits-set invalid case. Important symbol is `CLONE_FILES`.  
Dependencies/integration: none. Risks/study notes: valid unshare changes process state, but only file descriptor table sharing is targeted, minimizing disruption.

## `sources/systemtap/testsuite/systemtap.syscall/uselib.c`
Purpose: obsolete `uselib` coverage via raw syscall when defined, with notes that some kernels expose the number but implement `ni_syscall` or `quiet_ni_syscall`. Important symbols are `__NR_uselib` and `mlockall`.  
Dependencies/integration: no real shared library is loaded; `"blah"` is intentionally invalid. Risks/study notes: this is mostly there to ensure SystemTap can cope with partially-implemented legacy syscall slots.

## `sources/systemtap/testsuite/systemtap.syscall/userfaultfd.c`
Purpose: covers `userfaultfd` syscall creation plus a follow-up `ioctl(UFFDIO_API)` sanity check. Important symbols are `UFFD_API`, `struct uffdio_api`, and the local `userfaultfd()` wrapper.  
Dependencies/integration: guarded by `SYS_userfaultfd`; may still produce `ni_syscall` on unsupported kernels. Risks/study notes: ioctl coverage here is secondary, just enough to prove the fd is usable.

## `sources/systemtap/testsuite/systemtap.syscall/vforkwait.c`
Purpose: covers `vfork` followed by `wait4`, with arch-specific acceptance of libc rewriting `vfork` to `clone`/`clone2`. Important symbols are child busy-loop and `WNOHANG`.  
Dependencies/integration: child exits quickly with `_exit(0)`. Risks/study notes: mostly about fork-family syscall name normalization.

## `sources/systemtap/testsuite/systemtap.syscall/vhangup.c`
Purpose: forces `vhangup` to fail with `EPERM` by dropping `CAP_SYS_TTY_CONFIG` via raw `capget`/`capset` before calling it. Important symbols are `header`, `data`, `_LINUX_CAPABILITY_VERSION`, and capability bit twiddling.  
Dependencies/integration: uses kernel capability syscalls directly. Risks/study notes: this is one of the few tests that deliberately adjusts process capabilities to stabilize expected errno.

## `sources/systemtap/testsuite/systemtap.syscall/wait.c`
Purpose: covers `wait`, `waitpid`, and `waitid`, while accepting that some libc implementations route them to `wait4`. Important symbols are `GLIBC_SUPPORT`, repeated `fork` children, and `siginfo_t info` for `waitid`.  
Dependencies/integration: multiple fork/wait cycles with bad-pointer and invalid-options tests. Risks/study notes: very useful for understanding how SystemTap should attribute wait-family wrappers across kernels and libcs.

## `sources/systemtap/testsuite/systemtap.syscall/wait4.c`
Purpose: dedicated `wait4` coverage including nonexistent pid, `-1`, bad status pointer, bad options, and bad `rusage` pointer. Important symbol is `get_pid_max()` which reads `/proc/sys/kernel/pid_max` to construct a definitely-nonchild pid.  
Dependencies/integration: repeated child creation ensures the process always has a reapable target after failing variants. Risks/study notes: strong example of tests cleaning up after deliberately failing wait calls.

## `sources/systemtap/testsuite/systemtap.syscall/writev.c`
Purpose: basic `writev` coverage with invalid first `iov_len`, bad fd, bad `iovcnt`, zero-count success, and successful multi-entry write. Important symbols are `wr_iovec[3]`, `buf`, and `mlockall`.  
Dependencies/integration: writes to a temp file and closes it. Risks/study notes: simpler sibling of `pwritev.c`, focused on plain vector argument decoding.

## `sources/systemtap/testsuite/systemtap.syscall/xattr.c`
Purpose: extended-attribute coverage for `setxattr`, `getxattr`, `listxattr`, and `removexattr`, including both ASCII and binary attribute values. Important symbols are `PATH`, `XATTR_NAME`, `XATTR_VALUE`, the endian-sensitive `array[5]`, and many invalid path/name/value/size/flags cases.  
Dependencies/integration: creates a file and relies on xattr support in the filesystem. Risks/study notes: binary value trace expectations are endian-specific, making this file particularly ABI-aware.

## `sources/systemtap/testsuite/systemtap.unprivileged/embeddedc.awk`
Purpose: AWK parser that scans tapset source, prints normalized function prototypes, and classifies each function as `unprivileged`, `myproc-unprivileged`, `privileged`, or `no embedded C`. Important symbols/state are `isfunc`, `block`, `embedded`, `unprivileged`, `myproc_unprivileged`, and helper `finish_function()`.  
Dependencies/integration: relies on regex matching of SystemTap tapset syntax, embedded C delimiters (`%{ %}` and `%(` `% )`), and comment markers `/* unprivileged */`. Risks/study notes: block counting is heuristic and line-oriented, so malformed nesting or unusual formatting could misclassify functions; it is effectively a lightweight parser, not a full grammar.

## `sources/systemtap/testsuite/systemtap.unprivileged/libloop.c`
Purpose: small helper library for unprivileged probe tests, exposing both inline and non-inline functions with SDT probes and a heap allocation to trigger PLT activity. Important symbols are global `result`, `ilibloopfunc()`, `libloopfunc()`, and `STAP_PROBE(_test_, ...)`.  
Dependencies/integration: depends on `sys/sdt.h` probe macros and is intended to be linked with `loop.c`. Risks/study notes: inlining behavior and PLT activity appear intentional to exercise probe resolution and call-site handling.

## `sources/systemtap/testsuite/systemtap.unprivileged/loop.c`
Purpose: main executable for unprivileged tracing tests, combining inline calls, threaded execution, and SDT probes in a perpetual loop unless an argument is passed. Important symbols are thread entry `bar`, inline `ibar`, non-inline `tbar`, probe `STAP_PROBE(_test_, main_enter)`, and optional `NOSLEEP`.  
Dependencies/integration: links against `libloopfunc`, uses pthreads, and includes comments explaining DWARF call-site expectations for `.callee("tbar")` tests. Risks/study notes: this is explicitly crafted for debug-info/probe-behavior testing, not application logic.

## `sources/systemtap/testsuite/systemtap.unprivileged/test.py`
Purpose: trivial Python fixture defining `MyFunction()` and `second_func()` and calling `MyFunction()` under `__main__`. Important symbols are just those function names.  
Dependencies/integration: none visible beyond Python runtime; likely used by higher-level unprivileged language probing tests. Risks/study notes: `second_func()` is intentionally unused, suggesting tests may inspect symbol availability rather than runtime behavior alone.
