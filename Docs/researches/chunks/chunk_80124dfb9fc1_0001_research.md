# Chunk Research: chunk_80124dfb9fc1_0001

Source path: `sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interceptors.inc`
Line range: 1-7254

## Scope

This chunk covers the first 7,254 lines of `sanitizer_common_interceptors.inc`, the shared C++ include that supplies common libc/POSIX interceptors for sanitizer runtimes such as ASan, TSan, and MSan. It starts with platform symbol remapping and default macro hooks, then defines hundreds of conditional interceptors for strings, memory, stdio, formatted I/O, process/time APIs, user/group databases, networking, filesystems, signals, locale/conversion, pthread attributes, dynamic loading, semaphores, TLS, xattrs, XDR, file streams, sockets, stat/utmp helpers, and related libc APIs.

The range ends at line 7254 on the opening line of the `wcslen` interceptor block. The body of `wcslen` and any later interceptors/initialization logic are outside this chunk.

## APIs and Entry Points

- Required embedding macros are declared by contract in the file header: `COMMON_INTERCEPTOR_ENTER`, `COMMON_INTERCEPTOR_READ_RANGE`, `COMMON_INTERCEPTOR_WRITE_RANGE`, `COMMON_INTERCEPTOR_INITIALIZE_RANGE`, fd/dir acquire/release hooks, thread-name hooks, `COMMON_INTERCEPTOR_DLOPEN`, `COMMON_INTERCEPTOR_ON_EXIT`, mmap/munmap/string/error hooks, and related tool-specific hooks.
- Default no-op or fallback implementations are supplied for optional hooks: `COMMON_INTERCEPTOR_INITIALIZE_RANGE`, `COMMON_INTERCEPTOR_UNPOISON_PARAM`, `COMMON_INTERCEPTOR_FD_ACCESS`, `COMMON_INTERCEPTOR_HANDLE_RECVMSG`, file open/close hooks, library load/unload hooks, TLS range lookup, acquire/release, user-callback bracketing, mmap/munmap, string-copy, `strndup`, and strerror handling.
- Weak hook APIs are optionally declared for selected libc functions when `SANITIZER_INTERCEPTOR_HOOKS` is enabled, including hooks for `strcmp`, `strncmp`, `strcasecmp`, `strncasecmp`, `strstr`, `strcasestr`, `memmem`, and `memcmp`.
- Platform aliasing adjusts intercepted symbol names for FreeBSD, NetBSD, glibc no-long-double SPARC32 symbols, and musl 32-bit time64 symbols.
- Metadata helpers in this chunk include `FileMetadata`, `CommonInterceptorMetadata`, `MetadataHashMap`, `SetInterceptorMetadata`, `GetInterceptorMetadata`, and `DeleteInterceptorMetadata`, used mainly for `open_memstream`/`open_wmemstream` stream state.
- Helper routines covered here include iovec readers/writers, tm/passwd/group/mntent/hostent/glob unpoisoners, stat/string conversion helpers, message-header readers/writers, `unpoison_file`, XDR callback wrappers, `fopencookie` callback wrappers, pthread-attribute getter generator macros, and TLS dynamic-thread-local-storage handling.
- Conditional `INIT_*` macros are defined beside each interceptor group. These are not invoked in this chunk but are intended to be collected by the later common-interceptor initialization routine outside this line range.

## Interceptor Groups

- String and memory APIs: `strlen`, `strnlen`, `strndup`, `__strndup`, `textdomain`, `strcmp`, `strncmp`, `strcasecmp`, `strncasecmp`, `strstr`, `strcasestr`, `strtok`, `memmem`, `strchr`, `strchrnul`, `strrchr`, `strspn`, `strcspn`, `strpbrk`, `memcmp`, `bcmp`, `memchr`, and `memrchr`.
- Floating-point split/output APIs: `frexp`, `frexpf`, `frexpl`, `modf`, `modff`, `modfl`, `sincos*`, `remquo*`, and `lgamma*`.
- Basic I/O APIs: `read`, `fread`, `pread`, `pread64`, `readv`, `preadv`, `preadv64`, `write`, `fwrite`, `pwrite`, `pwrite64`, `writev`, `pwritev`, `pwritev64`, `fgets`, `fputs`, `puts`, `getline`, `getdelim`, and `__getdelim`.
- Time and clock APIs: `time`, `localtime`, `localtime_r`, `gmtime`, `gmtime_r`, `ctime`, `ctime_r`, `asctime`, `asctime_r`, `mktime`, `strptime`, `clock_getres`, `clock_gettime`, `clock_settime`, CPU clock id lookups, POSIX timers, itimers, `timespec_get`, timerfd APIs, `times`, and `ftime`.
- Formatted I/O APIs: scanf families, ISO C99/C23 scanf names, printf families, checked printf variants, locale-specific printf variants, ISO C99 printf names, `asprintf`, `vasprintf`, and `setproctitle`.
- Process and control APIs: `prctl`, `posix_spawn`, `posix_spawnp`, wait APIs, `ptrace`, `_exit`, process vm read/write, `mincore`, `mlock`/`munlock`/`mlockall`/`munlockall`, and `mcheck`/`mprobe` no-op interceptors.
- User/group/name-service APIs: passwd/group lookup families, reentrant variants, enumeration setup/teardown, getgroups, initgroups, getmntent variants, getut/getutx families, and getloadavg.
- Networking APIs: `inet_ntop`, `inet_pton`, `inet_aton`, `getaddrinfo`, `getnameinfo`, `getsockname`, `gethostby*` variants, `getsockopt`, `accept`, `accept4`, `paccept`, `recvmsg`, `recvmmsg`, `sendmsg`, `sendmmsg`, `recv`, `recvfrom`, `send`, `sendto`, `getpeername`, eventfd read/write, Ethernet address helpers, interface-name/index helpers, and `getifaddrs`.
- Filesystem/path APIs: `glob`, `glob64`, base64 and DNS compression helpers, directory read/scandir APIs, `getcwd`, `get_current_dir_name`, `realpath`, `canonicalize_file_name`, `confstr`, statfs/statvfs families, xattr list/get families, stat/lstat and glibc `__xstat`/`__lxstat` families, tmp/tty/pts/ctermid path helpers, file open helpers, memstream/fmemopen, obstack, fflush/fclose, dlopen/dlclose, and getpass.
- Locale/conversion APIs: `setlocale`, ctype array unpoisoning on NetBSD, `strtoimax`/`strtoumax` and C23 variants, multibyte/wide conversion APIs, `iconv`, and error-string APIs.
- Signal and polling APIs: `poll`, `ppoll`, `wordexp`, `sigwait`, `sigwaitinfo`, `sigtimedwait`, sigset construction/logic APIs, `sigpending`, `sigprocmask`, and `pthread_sigmask`.
- Thread/synchronization APIs: pthread scheduling and affinity getters, pthread object-attribute getters, pthread name get/set, pthread cancellation setters, semaphore APIs, TLS resolver interception, and `__libc_thr_setcancelstate` aliasing.
- Serialization/custom stream APIs: XDR primitive/string/bytes interceptors, XDR record callback wrapping and cleanup, libio internals, `fopencookie`, and custom callback wrappers.

## Control Flow

- The file is not a standalone translation unit. It is included by sanitizer-specific interceptor files after the including tool defines the core `COMMON_INTERCEPTOR_*` behavior.
- Each interceptor generally follows the same pattern:
  1. Enter through `COMMON_INTERCEPTOR_ENTER` or `COMMON_INTERCEPTOR_ENTER_NOIGNORE` to build tool-specific context and suppress recursive interception as needed.
  2. Validate or mark input memory with `COMMON_INTERCEPTOR_READ_RANGE`/`READ_STRING`.
  3. Call the underlying libc symbol through `REAL(...)`, `WRAP(...)`, or `COMMON_INTERCEPTOR_BLOCK_REAL(...)`.
  4. Mark output memory initialized/written with `COMMON_INTERCEPTOR_WRITE_RANGE` or `COMMON_INTERCEPTOR_INITIALIZE_RANGE`.
  5. Emit sanitizer synchronization or fd/library/thread-name side effects, then return the real result.
- Several string and memory interceptors intentionally implement part of libc semantics themselves. Examples include manual byte loops for `strcmp`, `strncmp`, case-insensitive comparisons, and short-circuiting `memcmp`/`bcmp` behavior when `strict_memcmp` is disabled.
- Some interceptors have early bootstrap fallbacks when `COMMON_INTERCEPTOR_NOTHING_IS_INITIALIZED` is true, calling internal sanitizer helpers instead of `REAL(...)` for APIs that may be used before interceptor initialization.
- Blocking operations such as `read`, `write`, `wait`, `recv`, `send`, semaphore wait, polling, eventfd, and process vm APIs use `COMMON_INTERCEPTOR_BLOCK_REAL` so sanitizer runtimes can model blocking or release/reacquire runtime state.
- Callback-heavy APIs wrap user callbacks to unpoison arguments before control returns to user code. This occurs for `glob` alternate directory functions, `scandir` filters/comparators, XDR record callbacks, `fopencookie` I/O callbacks, and related stream APIs.
- Dynamic library loading uses `COMMON_INTERCEPTOR_ENTER_NOIGNORE`, invalidates the symbolizer module list after `dlopen`/`dlclose`, and calls library-loaded/unloaded hooks. A static-ASan test-only path can replace a filename matching the main program with `RTLD_DEFAULT`.
- File-stream state uses metadata only for memstream APIs: `open_memstream`/`open_wmemstream` store output pointer/size locations in the metadata map, then `fflush`/`fclose` use that metadata to initialize the produced buffer.
- The chunk defines many `INIT_*` macros but does not show the final `InitializeCommonInterceptors()` body. Initialization order and global storage construction for all groups are cross-chunk concerns.

## State and Side Effects

- Global/static state introduced or used in this chunk includes `interceptor_metadata_map`, thread-local glob/scandir callback pointers, `pglob_copy`, XDR record wrapper map state, pthread/qsort/scandir callback state, and small atomics such as the one-time `mlock` warning flag.
- Tool-visible memory state is the dominant side effect: interceptors mark user-supplied buffers as read before libc consumes them, and mark libc output buffers/returned static storage as initialized after success.
- fd and synchronization state is reported through hooks:
  - Reads/receives call fd access and acquire hooks on successful input.
  - Writes/sends call fd access and release hooks before/around output.
  - Accept-like calls report accepted sockets via `COMMON_INTERCEPTOR_FD_SOCKET_ACCEPT`.
  - Semaphores call acquire/release hooks around successful wait/post paths.
- Thread naming side effects are reported for `prctl(PR_SET_NAME)` and `pthread_setname_np`; name output buffers are marked on `PR_GET_NAME`, `pthread_getname_np`, `ttyname_r`, `ptsname_r`, and similar calls.
- Symbolizer state is explicitly invalidated after dynamic library load/unload.
- Some interceptors allocate sanitizer-internal wrapper state with `InternalAlloc` and free it later, notably XDR record wrappers and `fopencookie` wrappers.
- Several wrappers intentionally copy from a scratch/local buffer into potentially user-provided output only after checking the result, including `timespec_get`, `wcrtomb`, `wctomb`, and `backtrace`.

## Dependencies

- Internal sanitizer headers and APIs: `interception/interception.h`, `sanitizer_addrhashmap.h`, `sanitizer_dl.h`, `sanitizer_errno.h`, `sanitizer_placement_new.h`, `sanitizer_platform_interceptors.h`, `sanitizer_platform_limits_posix.h`, `sanitizer_symbolizer.h`, `sanitizer_tls_get_addr.h`, internal string/memory helpers, allocator helpers, atomics, `DTLS_on_tls_get_addr`, and `Symbolizer::GetOrInit()`.
- Generated/adjacent interceptor includes: `sanitizer_common_interceptors_format.inc`, `sanitizer_common_interceptors_ioctl.inc`, and `sanitizer_interceptors_ioctl_netbsd.inc`.
- Platform-limit types and constants: many `__sanitizer_*` structs and size constants, `struct_timespec_sz`, `struct_stat*_sz`, `struct_sockaddr_sz`, `siginfo_t_sz`, `mbstate_t_sz`, ptrace request constants, glob flags, semaphore types, XDR operation constants, xattr APIs, and OS-specific symbol names.
- Libc/POSIX APIs: the intercepted functions themselves, plus malloc/free/memset wrappers, dlsym/dlopen semantics, pthread APIs, NSS/user/group databases, resolver/network APIs, XDR/libio APIs, and platform-specific variants.
- Architecture/platform conditionals: NetBSD versioned symbols and ctype arrays, FreeBSD symbol aliases, musl time64 redirects, glibc symbol-version fallbacks, AArch64 PAC/BTI handling for `prctl`, PowerPC `__tls_get_addr_opt`, and s390 TLS-offset assembly.

## Risks and Edge Cases

- This include is macro-driven and highly platform-conditional. Changing a shared helper or default hook can alter sanitizer behavior across many tools and operating systems.
- Many comments repeat a known ASan risk: calling real libc may write to freed memory and corrupt ASan metadata before the interceptor can mark/check the target. This is especially visible for output-buffer APIs.
- Some wrappers intentionally avoid full validation because libc inputs can contain padding or partial initialization, such as sockaddr fields, `itimerval` padding, `sendto` destination addresses, or struct-specific conversions.
- `recvfrom` reads `*addrlen` when `srcaddr` is non-null without independently checking `addrlen`; correct libc contracts usually require it, but the local check is not explicit in this chunk.
- Callback wrappers store callback state in thread-local globals or heap wrappers. Incorrect nesting, unusual reentrancy, or missing cleanup in later paths can produce stale callback state or leaks.
- The XDR record `xdr_destroy` interceptor assumes a wrapper-map entry exists for `xdr->x_private`; if non-wrapped XDR objects are destroyed through this path, map assumptions become important.
- `sem_init` deliberately zeroes the entire `sem_t` via `REAL(memset)` to work around old glibc behavior. That is a compatibility workaround with observable memory effects before the real call.
- The `mlock` family is stubbed to return success with a one-time warning when enabled, changing kernel locking semantics to avoid Linux deadlock risk.
- `mcheck`, `mcheck_pedantic`, and `mprobe` are stubbed to return success/zero rather than delegating to libc, which suppresses those allocator-checking semantics under sanitizer runtimes.
- Several static or returned-storage APIs use `INITIALIZE_RANGE` rather than `WRITE_RANGE` to avoid false races or because the storage is owned by libc. Tool-specific meanings of those macros affect race/memory reports.
- The chunk ends mid-`wcslen`; any interpretation of wide-string coverage is incomplete until the next chunk is read.

## Unresolved Cross-Chunk References

- The body of `wcslen` and all later wide-character/string interceptors continue after line 7254.
- The final `InitializeCommonInterceptors()` function that expands the many `INIT_*` macros is outside this chunk, so registration order and any required metadata-map construction must be confirmed later.
- `interceptor_metadata_map` is declared here, but its placement-new initialization is expected later in the file.
- Some helper functions and macros are referenced but defined outside this chunk or in included files: `COMMON_INTERCEPT_FUNCTION*`, `INTERCEPTOR`, `REAL`, `WRAP`, `COMMON_INTERCEPTOR_BLOCK_REAL`, ioctl decoding helpers, scanf/printf format analyzers, `ptrace_data_arg`, `__sanitizer_in_addr_sz`, and many platform constants.
- Any final merged per-file assessment should combine this report with later chunks covering the rest of `sanitizer_common_interceptors.inc`, especially initialization, remaining wchar/locale/process APIs, and end-of-file platform cleanup.
