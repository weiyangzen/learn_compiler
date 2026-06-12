# Chunk Research: chunk_29043b4f4aba_0002

Source path: `sources/llvm-project/compiler-rt/include/sanitizer/netbsd_syscall_hooks.h`
Line range: 3656-5005

## Scope

This chunk is the closing declaration section of the generated NetBSD sanitizer syscall hook public header. It starts at the final parameter line of `__sanitizer_syscall_post_impl___syscall`, whose prototype begins before this chunk, then declares the remaining `__sanitizer_syscall_pre_impl_*` and `__sanitizer_syscall_post_impl_*` entry points from `lseek` through `lpathconf`. It also contains skipped-syscall comments, one conditional declaration block for `__ntp_gettime50`, the closing `extern "C"` guard, the generated-file warning, and the include-guard `#endif`.

The content is declaration-only C/C++ interface surface. There are no macro wrappers in this line range, no inline bodies, and no executable control flow. The visible declarations are part of the public sanitizer syscall API documented at the top of the file: callers invoke the non-`impl` wrappers around raw NetBSD syscalls, while sanitizer runtimes provide the `*_impl_*` hook implementations.

## APIs And Declarations

- The chunk contains 273 complete `__sanitizer_syscall_pre_impl_<name>` prototypes and 273 complete `__sanitizer_syscall_post_impl_<name>` prototypes, plus the final line of the preceding `__sanitizer_syscall_post_impl___syscall` prototype.
- Every visible hook returns `void`. Pre hooks take syscall arguments converted to `long long`; post hooks take syscall result `res` first, followed by the same syscall arguments.
- Pointer, descriptor, size, flag, and structure arguments are all declared as `long long` at this public header boundary. The generated wrappers earlier in the file cast user arguments into this uniform ABI.
- The visible skipped markers cover syscall numbers 211-219, 267-269, 326-329, 336-339, 341-342, 352-353, 407-409, 448 under the `#else` branch, and 452.
- Lines 4728-4734 conditionally declare `__sanitizer_syscall_{pre,post}_impl___ntp_gettime50` only when `defined(NTP) || !defined(_KERNEL_OPT)`; otherwise syscall 448 is represented as skipped.

Major syscall families visible in this chunk include:

- File offsets, filesystem metadata, and path operations: `lseek`, `truncate`, `ftruncate`, `compat_50_futimes`, `__posix_rename`, `compat_30_getdents`, `minherit`, `lchmod`, `lchown`, `compat_50_lutimes`, `__msync13`, `compat_30___stat13`, `compat_30___fstat13`, `compat_30___lstat13`, `__getcwd`, `fchroot`, file-handle operations, `lchflags`, `__stat50`, `__fstat50`, `__lstat50`, `__mknod50`, `__fhstat50`, and `lpathconf`.
- System V IPC and POSIX IPC: compatibility and current forms of `semctl`, `semget`, `semop`, `semconfig`, `msgctl`, `msgget`, `msgsnd`, `msgrcv`, `shmctl`, `shmat`, `shmdt`, `shmget`, kernel semaphores `_ksem_*`, and message queues `mq_*`.
- Time, timers, clocks, and polling: `compat_50_clock_gettime`, `compat_50_clock_settime`, `compat_50_clock_getres`, timer create/delete/get/set hooks, `compat_50_nanosleep`, `compat_50___sigtimedwait`, `compat_50_pselect`, `compat_50_pollts`, `__select50`, `__gettimeofday50`, `__settimeofday50`, `__utimes50`, `__adjtime50`, `__setitimer50`, `__getitimer50`, `__clock_gettime50`, `__clock_settime50`, `__clock_getres50`, `__nanosleep50`, `____sigtimedwait50`, `__pselect50`, `__pollts50`, and `clock_nanosleep`.
- Signals, process, scheduling, and LWP/threading: `getpgid`, `reboot`, `poll`, `__sigaltstack14`, `__vfork14`, POSIX chown variants, `getsid`, `__clone`, `compat_16___sigaction14`, signal pending/mask/suspend/return hooks, `getcontext`, `setcontext`, the `_lwp_*` family, legacy scheduler activations `compat_60_sa_*`, `__sigaction_sigtramp`, `rasctl`, scheduler parameter/affinity/protection hooks, `__wait450`, `posix_spawn`, `____lwp_park60`, and `wait6`.
- Kernel and system-control interfaces: `__sysctl`, `modctl`, `swapctl`, `fktrace`, `utrace`, `issetugid`, `kqueue`, `compat_50_kevent`, `kqueue1`, `paccept`, processor-set calls, `clock_getcpuclockid2`, and `__quotactl`.
- Extended attributes and ACLs: `extattrctl`, `extattr_*_{file,fd,link}` set/get/delete/list hooks, POSIX-style `setxattr`/`getxattr`/`listxattr`/`removexattr` variants, and `__acl_*_{link,file,fd}` get/set/delete/check hooks.
- At-style and newer filesystem entry points: `pipe2`, `dup3`, `linkat`, `renameat`, `mkfifoat`, `mknodat`, `mkdirat`, `faccessat`, `fchmodat`, `fchownat`, `fexecve`, `fstatat`, `utimensat`, `openat`, `readlinkat`, `symlinkat`, `unlinkat`, and `futimens`.
- VFS/statvfs and file-handle versioned calls: `compat_90_getvfsstat`, `compat_90_statvfs1`, `compat_90_fstatvfs1`, `compat_30_fhstatvfs1`, `compat_90_fhstatvfs1`, `__getvfsstat90`, `__statvfs190`, `__fstatvfs190`, and `__fhstatvfs190`.
- AIO and vector/socket-like I/O: `preadv`, `pwritev`, `aio_cancel`, `aio_error`, `aio_fsync`, `aio_read`, `aio_return`, `compat_50_aio_suspend`, `aio_write`, `lio_listio`, `recvmmsg`, and `sendmmsg`.
- Memory and resource management: `mlock`, `munlock`, `mlockall`, `munlockall`, `mremap`, `posix_fallocate`, `fdiscard`, and `fsync_range`.

## Control Flow

There is no runtime control flow in this chunk. The only local branching is preprocessing:

1. `#if defined(NTP) || !defined(_KERNEL_OPT)` controls whether syscall 448 has generated hook declarations for `__ntp_gettime50` or a skipped-syscall comment.
2. `#ifdef __cplusplus` closes the `extern "C"` block opened earlier in the header.
3. The final `#endif` closes `SANITIZER_NETBSD_SYSCALL_HOOKS_H`.

The effective runtime flow is external and generated:

1. Client or interceptor code calls an earlier wrapper macro such as `__sanitizer_syscall_pre_lseek(...)`.
2. That macro casts each argument to `long long` and calls the corresponding `__sanitizer_syscall_pre_impl_lseek(...)` declared in this chunk.
3. The raw syscall executes outside this header.
4. The matching post wrapper passes `res` and the original arguments to `__sanitizer_syscall_post_impl_lseek(...)`.
5. The implementation in `sanitizer_syscalls_netbsd.inc`, included by ASan/MSan/TSan/HWASan interceptors, maps the hook body to sanitizer-specific memory-range, synchronization, file-descriptor, fork, and post-write callbacks.

## State And Data Effects

- This header range declares functions only; it owns no mutable data, performs no reads or writes, and changes no sanitizer state by itself.
- The declared hooks are state-observation and state-update extension points for sanitizer runtimes. Implementations may validate user memory before the kernel reads it, mark output buffers initialized after the kernel writes them, model synchronization, or track file descriptor state.
- The uniform `long long` ABI is part of the state contract: pointer-like arguments, lengths, file descriptors, flags, and syscall result values must be forwarded without truncation from the public wrapper layer to the generated implementation layer.
- Pre/post pair ordering is an invariant for consumers. A pre hook models syscall inputs before kernel execution; a post hook may use `res` to decide whether kernel output should be trusted and marked.
- Skipped syscall comments intentionally represent absent or unsupported syscall numbers. They preserve generated ordering and syscall-number traceability without creating callable declarations.

## Dependencies

- The file is generated by `sources/llvm-project/compiler-rt/utils/generate_netbsd_syscalls.awk`, as documented in the header and reflected by the generated declaration pattern.
- The matching generated implementations live in `sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_syscalls_netbsd.inc`. That file defines `PRE_SYSCALL(name)` and `POST_SYSCALL(name)` into the full `__sanitizer_syscall_{pre,post}_impl_<name>` symbols and supplies hook bodies.
- `sanitizer_syscalls_netbsd.inc` is included by NetBSD-enabled interceptor code in `lib/asan/asan_interceptors.cpp`, `lib/msan/msan_interceptors.cpp`, `lib/tsan/rtl/tsan_interceptors_posix.cpp`, and `lib/hwasan/hwasan_interceptors.cpp`.
- The implementation file depends on sanitizer runtime macros such as `COMMON_SYSCALL_PRE_READ_RANGE`, `COMMON_SYSCALL_PRE_WRITE_RANGE`, `COMMON_SYSCALL_POST_WRITE_RANGE`, `COMMON_SYSCALL_ACQUIRE`, `COMMON_SYSCALL_RELEASE`, `COMMON_SYSCALL_FD_ACQUIRE`, `COMMON_SYSCALL_FD_RELEASE`, and fork hooks. Those macros are defined by the including sanitizer runtime.
- `sources/llvm-project/compiler-rt/include/CMakeLists.txt` installs `sanitizer/netbsd_syscall_hooks.h` as part of the compiler-rt sanitizer public include surface.
- The authoritative syscall list and compatibility naming come from the generated source metadata noted in the header: NetBSD `syscalls.master` revision `1.306` from 2020-08-14.

## Risks And Invariants

- The range starts in the middle of a prototype. Line 3656 is the final parameter line of `__sanitizer_syscall_post_impl___syscall`, which begins before this chunk. Chunk-local syntax checks must account for that cross-boundary declaration.
- The pre/post prototype signatures must exactly match the wrapper macros earlier in the file and the generated bodies in `sanitizer_syscalls_netbsd.inc`. Any argument-order, arity, or name drift causes compile failures or, worse, incorrect syscall modeling.
- The `long long` casting convention is ABI-sensitive. Changing parameter types locally would diverge from the generated wrappers and may break C/C++ callers or sanitizer interceptor linkage.
- Conditional availability for `__ntp_gettime50` must match the same preprocessor condition in the implementation file. If the header and implementation conditions diverge, some NetBSD configurations will see missing declarations or unresolved symbols.
- Compatibility suffixes such as `compat_14`, `compat_16`, `compat_30`, `compat_50`, `compat_60`, and `compat_90` encode NetBSD ABI versions. Renaming them to simpler syscall names would break generated macro lookup and compatibility mappings.
- Skipped syscall comments are semantically meaningful generated placeholders. Removing or renumbering them would make future generator diffs and syscall-number audits harder even though they do not compile into symbols.
- Many implementation bodies are placeholders or partial models in the `.inc` file. The header makes these hooks callable, but correctness depends on each generated body accurately marking input and output memory ranges.
- The file is explicitly generated. Manual edits are high risk unless the AWK generator and NetBSD syscall source are updated consistently.

## Unresolved Cross-Chunk References

- The wrapper macros for all visible declarations are earlier in this same header, outside this chunk. They define the public `__sanitizer_syscall_pre_<name>` and `__sanitizer_syscall_post_<name>` API that casts into these `*_impl_*` declarations.
- The opening include guard, C++ `extern "C"` opening, public comments, compatibility aliases, and many earlier syscall declarations are outside this chunk.
- The full `__sanitizer_syscall_post_impl___syscall` prototype begins before line 3656; this chunk only contains its final argument line.
- The actual hook implementations and sanitizer-specific effects are outside this header in `sanitizer_syscalls_netbsd.inc` and the runtime interceptor files that include it.
- Validation of syscall numbering, skipped entries, compatibility names, and the `NTP`/`_KERNEL_OPT` branch requires the generator input from NetBSD `syscalls.master`, which is not present in this chunk.
