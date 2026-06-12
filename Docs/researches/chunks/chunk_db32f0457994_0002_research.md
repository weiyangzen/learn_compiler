# Chunk Research: chunk_db32f0457994_0002

Source: `sources/gcc/libsanitizer/include/sanitizer/netbsd_syscall_hooks.h`
Line range: 3656-5005

## Scope

This chunk is the final implementation-declaration block of the generated NetBSD sanitizer syscall hook header. It starts in the middle of the `__sanitizer_syscall_post_impl___syscall` prototype, then declares the `pre_impl` and `post_impl` entry points for NetBSD syscall numbers roughly 199 through 499, records skipped syscall slots, conditionally declares one NTP-related hook pair, closes the C++ `extern "C"` block, and ends the include guard.

The visible content is declarations only. There are no hook bodies, no macro wrappers, and no local executable logic in this chunk.

## APIs and Entry Points

- Main exported declaration pattern: for each syscall with a hook, this chunk declares `void __sanitizer_syscall_pre_impl_<name>(...)` and `void __sanitizer_syscall_post_impl_<name>(long long res, ...)`.
- All syscall arguments are represented as `long long`, including file descriptors, pointers, lengths, flags, IDs, and padding slots such as `PAD`. Post hooks take the syscall result as their first argument and then repeat the original syscall arguments.
- The chunk declares 273 syscall hook pairs visible as pre-hook names, or 546 function prototypes when counting pre and post declarations together.
- The chunk begins with the end of the varargs-style indirect syscall pair `__sanitizer_syscall_{pre,post}_impl___syscall`, inherited from the previous chunk boundary.
- File-position and size hooks include `lseek`, `truncate`, `ftruncate`, `fdatasync`, `fsync_range`, `posix_fadvise`, `__posix_fadvise50`, `posix_fallocate`, and `fdiscard`.
- System-control, memory, module, and tracing hooks include `__sysctl`, `mlock`, `munlock`, `mlockall`, `munlockall`, `minherit`, `__msync13`, `mremap`, `modctl`, `fktrace`, `utrace`, `rasctl`, `swapctl`, `reboot`, and `undelete`.
- SysV IPC hooks include `compat_14___semctl`, `semget`, `semop`, `semconfig`, `compat_50_____semctl13`, `_____semctl50`, `compat_14_msgctl`, `msgget`, `msgsnd`, `msgrcv`, `compat_50___msgctl13`, `__msgctl50`, `shmat`, `compat_14_shmctl`, `shmdt`, `shmget`, `compat_50___shmctl13`, and `__shmctl50`.
- POSIX semaphore and message queue hooks include `_ksem_*`, `mq_*`, `compat_50_mq_timedsend`, `compat_50_mq_timedreceive`, `__mq_timedsend50`, and `__mq_timedreceive50`.
- Timer, time, and signal hooks include `compat_50_clock_gettime`, `compat_50_clock_settime`, `compat_50_clock_getres`, `timer_create`, `timer_delete`, `compat_50_timer_settime`, `compat_50_timer_gettime`, `timer_getoverrun`, `compat_50_nanosleep`, `compat_50___sigtimedwait`, `sigqueueinfo`, `compat_16___sigaction14`, `__sigpending14`, `__sigprocmask14`, `__sigsuspend14`, `compat_16___sigreturn14`, `__sigaltstack14`, `__sigaction_sigtramp`, `__select50`, `__gettimeofday50`, `__settimeofday50`, `__utimes50`, `__adjtime50`, `__setitimer50`, `__getitimer50`, `__clock_gettime50`, `__clock_settime50`, `__clock_getres50`, `__nanosleep50`, `____sigtimedwait50`, `clock_nanosleep`, and `clock_getcpuclockid2`.
- Process, context, scheduling, and LWP hooks include `getpgid`, `getsid`, `__vfork14`, `__clone`, `getcontext`, `setcontext`, `_lwp_*`, `compat_50__lwp_park`, `compat_60__lwp_park`, `____lwp_park60`, `compat_60_sa_*`, `_sched_*`, `sched_yield`, `pset_*`, `_pset_bind`, `wait6`, `__wait450`, and `__getrusage50`.
- Filesystem metadata, path, and descriptor hooks include `__posix_rename`, `lchmod`, `lchown`, `compat_50_lutimes`, `compat_30___stat13`, `compat_30___fstat13`, `compat_30___lstat13`, `__getcwd`, `fchroot`, file-handle variants such as `compat_30_fhopen`, `__fhopen40`, and `__fhstat50`, plus modern `*at` calls such as `linkat`, `renameat`, `mkfifoat`, `mknodat`, `mkdirat`, `faccessat`, `fchmodat`, `fchownat`, `fexecve`, `fstatat`, `utimensat`, `openat`, `readlinkat`, `symlinkat`, and `unlinkat`.
- Event and socket-related hooks include `poll`, `kqueue`, `compat_50_kevent`, `__kevent50`, `kqueue1`, `paccept`, `recvmmsg`, `sendmmsg`, and `__socket30`.
- Extended attributes and ACL hooks include `extattrctl`, `extattr_set/get/delete/list_{file,fd,link}`, Linux-style `setxattr`/`getxattr`/`listxattr`/`removexattr` families and their `l*`/`f*` variants, plus `__acl_*_{link,file,fd}` get/set/delete/aclcheck variants.
- Asynchronous I/O hooks include `aio_cancel`, `aio_error`, `aio_fsync`, `aio_read`, `aio_return`, `compat_50_aio_suspend`, `aio_write`, `lio_listio`, and `__aio_suspend50`.
- Mount, VFS, and quota hooks include `__mount50`, `compat_90_getvfsstat`, `compat_90_statvfs1`, `compat_90_fstatvfs1`, `compat_30_fhstatvfs1`, `compat_90_fhstatvfs1`, `__getvfsstat90`, `__statvfs190`, `__fstatvfs190`, `__fhstatvfs190`, and `__quotactl`.
- Miscellaneous newer hooks include `pipe2`, `dup3`, `posix_spawn`, `uuidgen`, `__mknod50`, and `lpathconf`.

## Control Flow

There is no runtime control flow in this slice. Its structural flow is generated declaration order:

1. Continue the prototype sequence from the previous chunk with the tail of `__sanitizer_syscall_post_impl___syscall`.
2. Declare paired pre/post implementation functions for each non-skipped NetBSD syscall slot in ascending syscall-table order.
3. Preserve unavailable or intentionally unsupported syscall numbers as comments such as `/* syscall 211 has been skipped */`.
4. Use one preprocessor branch for syscall 448: declare `__ntp_gettime50` hooks when `defined(NTP) || !defined(_KERNEL_OPT)`, otherwise record syscall 448 as skipped.
5. Close `extern "C"` when compiling as C++ and close `SANITIZER_NETBSD_SYSCALL_HOOKS_H`.

The callable flow is defined outside this chunk: earlier public macros such as `__sanitizer_syscall_pre_lseek(...)` cast arguments to `long long` and call the corresponding `__sanitizer_syscall_pre_impl_lseek(...)`; sanitizer runtime code must provide the implementation bodies.

## State and Data Model

- This chunk declares no variables, no structs, no enums, and no inline helpers.
- The only state encoded here is ABI shape: symbol names, C linkage, argument order, result placement for post hooks, and skipped syscall positions.
- Pointer-like arguments are intentionally untyped `long long` values. Hook implementations must reinterpret them according to the NetBSD syscall ABI and syscall-specific structure layouts.
- Compatibility suffixes encode historical NetBSD ABI variants, for example `compat_14`, `compat_16`, `compat_30`, `compat_50`, `compat_60`, `compat_90`, and generated names such as `__stat50` or `__statvfs190`.
- `PAD` parameters appear in prototypes for split or alignment-sensitive arguments such as `lseek`, `truncate`, `ftruncate`, `preadv`, `pwritev`, `mknodat`, `__posix_fadvise50`, `posix_fallocate`, and `fdiscard`. These placeholders are part of the generated syscall ABI signature and must stay aligned with wrapper macros and implementations.

## Dependencies

- The chunk depends on the header-level guard and C++ linkage block opened earlier in the same file. `extern "C"` begins at line 2861 and is closed in this chunk at lines 4999-5001.
- The public macro layer is earlier in the file. Those macros expose names without `_impl_`, cast arguments to `long long`, and dispatch to the prototypes declared here.
- Implementations are external to this public header, in the active sanitizer runtime for the platform. Linkage succeeds only if the runtime supplies matching `__sanitizer_syscall_pre_impl_*` and `__sanitizer_syscall_post_impl_*` symbols or otherwise handles the expected hook interface.
- The declarations are generated from NetBSD `syscalls.master` by `generate_netbsd_syscalls.awk`, as stated in the file header. Manual edits risk divergence from the syscall table and from the generated macro block.
- Consumers depend on NetBSD syscall numbering and ABI names. The skipped comments preserve table position knowledge for source readers and for regeneration comparisons, even though they are not compiled declarations.
- The single `NTP` / `_KERNEL_OPT` conditional means the available declaration set can differ by compile configuration for `__ntp_gettime50`.

## Risks and Fragile Areas

- Signature drift is the main risk. Because wrapper macros, declarations, and runtime implementations must agree exactly on name, argument count, argument order, padding slots, and result placement, any local edit can produce compile errors or worse, incorrectly interpreted syscall arguments.
- The all-`long long` ABI flattens type information. This is intentional for sanitizer syscall hooks, but it means static type checking will not catch swapped pointer, size, flag, descriptor, or ID parameters.
- The chunk contains generated compatibility names with multiple leading underscores, such as `_____semctl50`, `____sigtimedwait50`, and `____lwp_park60`. These are easy to mistype and should be treated as generator-owned symbols.
- Conditional declaration of `__ntp_gettime50` can create build-configuration-specific availability. Runtime sources and macro wrappers must use matching preprocessor conditions.
- Skipped syscall comments are not inert documentation for maintainers of the generator: they encode missing table entries and should remain synchronized with the generated syscall order.
- The chunk closes the file-level `extern "C"` block and include guard. Truncation or accidental insertion after the closing `#endif` would affect the whole public interface.
- As a public sanitizer interface header under GCC's imported libsanitizer tree, local changes may be overwritten or conflict with upstream LLVM/GCC libsanitizer imports.

## Unresolved Cross-Chunk References

- The macro wrappers for all hook declarations in this chunk are earlier in `netbsd_syscall_hooks.h`, outside the requested line range. For example, `__sanitizer_syscall_pre_lseek` is defined earlier and dispatches to `__sanitizer_syscall_pre_impl_lseek`, which is declared here.
- The opening of the `extern "C"` block and many earlier implementation declarations are before this chunk. This chunk only closes that linkage region.
- The implementation bodies for every `__sanitizer_syscall_*_impl_*` symbol are outside this header and outside this chunk.
- The generator script `generate_netbsd_syscalls.awk` and the NetBSD `syscalls.master` source data are not visible in this slice, so the reason for each skipped syscall or compatibility signature cannot be fully validated from this chunk alone.
- The file-level merged research should connect this chunk's implementation prototypes back to the earlier public macro declarations and the header comment that describes the intended pre-syscall/syscall/post-syscall usage pattern.
