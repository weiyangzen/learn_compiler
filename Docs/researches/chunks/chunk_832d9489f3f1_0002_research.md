# Chunk Research: chunk_832d9489f3f1_0002

Source path: `sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interceptors.inc`
Line range: 7255-10719

## Scope

This chunk is the final large section of `sanitizer_common_interceptors.inc`. It starts inside the `SANITIZER_INTERCEPT_WCSLEN` block, after the `wcslen` interceptor declaration has already opened, and runs through the end of `InitializeCommonInterceptors()`.

The code is a platform-gated collection of sanitizer common interceptors for libc, BSD, NetBSD, FreeBSD, Linux, and POSIX-ish APIs. Each block follows the same core pattern: enter the interceptor, mark user inputs as read, call the real libc/runtime function, mark outputs as initialized/written, sometimes adjust file-descriptor or FILE metadata, then expose an `INIT_*` macro that registers the interceptor in the global initializer. The final initializer also includes `sanitizer_common_interceptors_netbsd_compat.inc`, declares `InitializeMemintrinsicInterceptors()`, creates POSIX metadata storage, and invokes both earlier-chunk and current-chunk `INIT_*` macros.

## APIs

- Wide-character/string transform APIs: `wcslen`, `wcsnlen`, `wcscat`, `wcsncat`, `wcsdup`, `strxfrm`, `strxfrm_l`, `__strxfrm_l`, `wcsxfrm`, `wcsxfrm_l`, and `__wcsxfrm_l`. These use `internal_wcslen`, `internal_wcsnlen`, `internal_strlen`, and the shared `STRXFRM_INTERCEPTOR_IMPL` macro to model read/write ranges.
- Account, identity, access, group, and link APIs: `acct`, `user_from_uid`, `uid_from_user`, `group_from_gid`, `gid_from_group`, `access`, `faccessat`, `getgrouplist`, `getgroupmembership`, `readlink`, `readlinkat`, `name_to_handle_at`, and `open_by_handle_at`.
- String, memory mapping, device, tty, protocol, network, mount, and buffer APIs: `strlcpy`, `strlcat`, `mmap`, `munmap`, `mprotect`, `mmap64`, `devname`, `devname_r`, `fgetln`, `strmode`, `getttyent`, `getttynam`, `setttyentpath`, `getprotoent`, `getprotobyname`, `getprotobynumber`, their `_r` variants, `getnetent`, `getnetbyname`, `getnetbyaddr`, `getmntinfo`, `mi_vector_hash`, `setvbuf`, `setbuf`, `setbuffer`, `setlinebuf`, and `getvfsstat`.
- Regex, filesystem traversal, sysctl, module, conversion, Capsicum, and checksum APIs: `regcomp`, `regexec`, `regerror`, `regfree`, `regnsub`, `regasub`, `fts_open`, `fts_read`, `fts_children`, `fts_set`, `fts_close`, `sysctl`, `sysctlbyname`, `sysctlnametomib`, `asysctl`, `asysctlbyname`, `sysctlgetmibinfo`, `nl_langinfo`, `modctl`, `strtonum`, `fparseln`, `statvfs1`, `fstatvfs1`, `strtoi`, `strtou`, Capsicum rights/ioctl calls, `SHA1*`, `MD4*`, `RMD160*`, and `MD2*`.
- BSD visibility, CDB, fstab, random, process-pipe, callback-backed FILE, device-name, shell-list, and StringList APIs: `vis`, `nvis`, `strvis*`, `svis`, `snvis`, `unvis`, `strunvis*`, `cdbr_*`, `cdbw_*`, `getfsent`, `getfsspec`, `getfsfile`, `arc4random_buf`, `arc4random_addrandom`, `popen`, `popenve`, `pclose`, `funopen`, `funopen2`, `fdevname`, `fdevname_r`, `getusershell`, `sl_init`, `sl_add`, `sl_find`, and `sl_free`.
- Random, sort/search, signal, process, system identity, argp, CPU affinity, vector I/O, freadlink, and service database APIs: `getrandom`, `getentropy`, `qsort_r`, `qsort`, `bsearch`, `sigaltstack`, `procctl`, `uname`, `__xuname`, `argp_parse`, `cpuset_getaffinity`, `preadv2`, `pwritev2`, `freadlink`, `getservent_r`, `getservbyname_r`, and `getservbyport_r`.
- Initializer API: `InitializeCommonInterceptors()` is the registration hub. It constructs `interceptor_metadata_map` under `SI_POSIX`, calls `__sanitizer::InitializeMemintrinsicInterceptors()`, then expands all `INIT_*` macros from both earlier chunks and this chunk.

## Control Flow

Most interceptors have a straight-line wrapper flow: `COMMON_INTERCEPTOR_ENTER`, optional input range checks, `REAL(...)` invocation or a blocking-real variant, optional output poisoning/unpoisoning annotations, and return of the real result. Registration is controlled by `SANITIZER_INTERCEPT_*` feature macros; disabled blocks define empty `INIT_*` macros so `InitializeCommonInterceptors()` can unconditionally call them.

String and wide-string wrappers compute lengths before calling the real function when they need to annotate both source and destination buffers. `strlcat` reuses `WRAP(strlcpy)` on `dst + len` after checking the existing destination prefix. The transform wrappers use `res < len` to decide whether the destination contains a complete initialized result.

Memory mapping wrappers have early-runtime bypasses. `mmap`, `munmap`, `mprotect`, `mmap64`, `sysctl`, `sysctlbyname`, and Linux `uname` can call internal implementations when `COMMON_INTERCEPTOR_NOTHING_IS_INITIALIZED` is true. `mmap` and `mmap64` also report write-execute mappings through `ReportMmapWriteExec`, while `mprotect` adjusts malloc-zone protection before calling the real function.

Network/database-style wrappers recursively annotate returned aggregate structures and strings. `write_protoent()` walks `p_aliases`; `getnet*` blocks repeat the same alias-array handling inline. Reentrant protocol and service wrappers mark the result pointer first, then annotate either the returned struct and backing buffer or the nested protocol-entry fields.

FILE and descriptor wrappers maintain sanitizer-side state. `setvbuf`/`setbuf`/`setbuffer` mark user buffers and unpoison the `FILE`; `popen` and `popenve` call `COMMON_INTERCEPTOR_FILE_OPEN`; `pclose` calls `COMMON_INTERCEPTOR_FILE_CLOSE`, then uses `GetInterceptorMetadata()` and `DeleteInterceptorMetadata()` to initialize tracked file buffers after close. `preadv2`, `pwritev2`, `freadlink`, `fdevname`, `fstatvfs1`, and `cdbw_output` emit FD access/acquire/release hooks.

Callback-heavy wrappers add adapter state. `funopen` and `funopen2` allocate wrapped cookie records with `InternalAlloc`, install trampoline callbacks that unpoison callback parameters, dispatch to the original callback and cookie, and free the wrapper in the close trampoline. `qsort_r` and `qsort` wrap comparators so comparator arguments are initialized before user callbacks run; the non-`qsort_r` path stores comparator and element size in `THREADLOCAL` state and handles recursive/interposable qsort implementations. `bsearch` passes a parameter struct as the key to a wrapped comparator.

The final `InitializeCommonInterceptors()` is ordered registration, not runtime API behavior. It first registers memory intrinsics, then expands a long list of `INIT_*` macros. The list includes many macros defined in earlier chunks, then this chunk's tail macros, and finally `INIT___PRINTF_CHK` plus service reentrant interceptors. The call `INIT_PROCCTL` lacks a trailing semicolon at the call site, relying on the macro body to supply one.

## State

- Conditional compilation state is dominated by `SANITIZER_INTERCEPT_*`, `SANITIZER_NETBSD`, `SANITIZER_LINUX`, and `SI_POSIX`. These macros choose which wrappers exist, which registration macros expand, and a few ABI-specific details such as `devname_r` return semantics and `getmntinfo` structure size.
- Sanitizer metadata state includes `interceptor_metadata_map`, `MetadataHashMap`, `FileMetadata`, and file-descriptor/FILE hooks. This chunk creates the metadata map storage in `InitializeCommonInterceptors()` and later relies on it for `pclose`.
- The range depends on many sanitizer ABI-size constants: `struct_ttyent_sz`, `struct_statvfs_sz`, `struct_statfs_sz`, `struct_regex_sz`, `struct_regmatch_sz`, `struct_FTS_sz`, `struct_FTSENT_sz`, digest context sizes and return lengths, `struct_fstab_sz`, `struct_stack_t_sz`, `struct_procctl_reaper_*_sz`, `struct_utsname_sz`, `fpos_t_sz`, and `__sanitizer_bufsiz`.
- Callback wrapper state appears in `WrappedFunopenCookie`, `WrappedFunopen2Cookie`, `qsort_r_compar_params`, `bsearch_compar_params`, and thread-local `qsort_compar`/`qsort_size`.
- Output-buffer state is often length-dependent: `name_to_handle_at` reads and then rewrites `handle_bytes`; sysctl wrappers read `oldlenp` before the call and use the post-call length for writes; `getmntinfo`, `getvfsstat`, CDB readers, and service/protocol reentrant functions use returned counts or length pointers to mark backing storage.

## Dependencies

- Interceptor framework macros and hooks defined outside this chunk: `INTERCEPTOR`, `REAL`, `WRAP`, `COMMON_INTERCEPTOR_ENTER`, `COMMON_INTERCEPTOR_READ_RANGE`, `COMMON_INTERCEPTOR_WRITE_RANGE`, `COMMON_INTERCEPTOR_READ_STRING`, `COMMON_INTERCEPTOR_COPY_STRING`, `COMMON_INTERCEPTOR_BLOCK_REAL`, `COMMON_INTERCEPTOR_FD_ACCESS`, `COMMON_INTERCEPTOR_FD_ACQUIRE`, `COMMON_INTERCEPTOR_FD_RELEASE`, `COMMON_INTERCEPTOR_FILE_OPEN`, `COMMON_INTERCEPTOR_FILE_CLOSE`, `COMMON_INTERCEPTOR_INITIALIZE_RANGE`, `COMMON_INTERCEPTOR_UNPOISON_PARAM`, and `COMMON_INTERCEPT_FUNCTION*`.
- Internal libc/runtime helpers: `internal_strlen`, `internal_strnlen`, `internal_wcslen`, `internal_wcsnlen`, `internal_mmap`, `internal_munmap`, `internal_mprotect`, `internal_sysctl`, `internal_sysctlbyname`, `internal_uname`, `Min`, `CHECK_NE`, `CHECK_EQ`, `InternalAlloc`, and `InternalFree`.
- Shared helpers from earlier chunks in the same file: `StrtolFixAndCheck`, `write_iovec`, `read_iovec`, `unpoison_file`, `MprotectMallocZones`, `ReportMmapWriteExec`, `GetInterceptorMetadata`, and `DeleteInterceptorMetadata`.
- Sanitizer platform type shims: `__sanitizer_FILE`, `__sanitizer_iovec`, `__sanitizer_file_handle`, `__sanitizer_protoent`, `__sanitizer_netent`, `__sanitizer_servent`, `__sanitizer_cap_rights_t`, `__sanitizer_cap_rights`, `__sanitizer_cdbr`, `__sanitizer_cdbw`, `__sanitizer_cpuset_t`, and module/Capsicum/StringList structs.
- External include dependency: line 10390 includes `sanitizer_common_interceptors_netbsd_compat.inc` before the final namespace declaration and initializer.
- Platform libc APIs must exist with the expected ABI when their `SANITIZER_INTERCEPT_*` macro is enabled. Several wrappers are clearly BSD/NetBSD/FreeBSD-specific (`funopen`, `funopen2`, `vis`, `cdb`, Capsicum, `procctl`, `__xuname`, `freadlink`) while others are Linux/POSIX-facing (`getrandom`, `preadv2`, `pwritev2`, `name_to_handle_at`).

## Risks

- The chunk begins in the middle of a conditional block. The opening `#if SANITIZER_INTERCEPT_WCSLEN` and the `INTERCEPTOR(..., wcslen, ...)` signature are outside this line range, so the first visible lines cannot be compiled or understood in isolation.
- Several wrappers assume non-null arguments after only partial checks. Examples include `readlink`/`readlinkat` reading `path` without a null guard, `name_to_handle_at` casting `handle` before checking it, and `getservbyname_r` calling `internal_strlen(name)` without checking `name`.
- Some wrappers mark outputs based on library-returned strings or lengths that may not be bounded by the caller's buffer size. `strlcpy` calls `internal_strlen(dst)` after the real call, `strnvis` and related `vis` wrappers may mark `ret + 1` even when the interface permits no terminator, and sysctl/CDB/service wrappers trust returned length pointers.
- Comparator preflight in `qsort`/`qsort_r` deliberately calls the user comparator on adjacent array elements before invoking the real sort. That detects memory issues early but can change observable behavior if comparators have side effects.
- `funopen` and `funopen2` allocate wrapper cookies before calling the real function. If `REAL(funopen*)` fails and does not later invoke the close callback, this chunk does not visibly free the allocated wrapper.
- The `procctl` interceptor reads `(void *)data` for many command cases without a null check. It also leaves `reapsz` set only through the enumerated switch cases, relying on the surrounding command range to be exhaustive.
- `cap_rights_is_valid` uses `REAL(cap_rights_is_valid(rights))`, unlike the normal `REAL(function)(args)` pattern. This may be intentional macro syntax in this codebase, but it is unusual and should be checked against the `REAL` macro definition before modifying.
- Initializer correctness depends on every earlier and current `INIT_*` macro expanding to valid syntax. The visible `INIT_PROCCTL` call lacks a semicolon, so its macro definition must keep the trailing `COMMON_INTERCEPT_FUNCTION(procctl)` behavior compatible with the adjacent `INIT_UNAME;`.
- Many structure-size constants and shim structs must match the target libc ABI exactly. Wrong sizes would cause false negatives, false positives, or out-of-bounds annotations in returned libc structures.

## Unresolved Cross-Chunk References

- The opening of `SANITIZER_INTERCEPT_WCSLEN` and the `wcslen` function signature are immediately before this chunk.
- Most common helpers and macro definitions are earlier in the same file or included headers: the interceptor framework, `STRTO*` fixup helpers, iovec readers/writers, FILE metadata helpers, mmap helpers, and FD hooks are only consumed here.
- A large part of `InitializeCommonInterceptors()` refers to `INIT_*` macros defined before line 7255, including string/memory, stdio, process, socket, pthread, stat, locale, scanf/printf, xattr, TLS, semaphore, and many other interceptors. This chunk is the registration join point but not the definitions for those earlier APIs.
- `INIT_TTYENTPATH` is defined in this chunk but is not visibly invoked in `InitializeCommonInterceptors()` in this line range; whether it is intentionally unused or registered through a compatibility include is not resolved here.
- The included `sanitizer_common_interceptors_netbsd_compat.inc` may define additional compatibility interceptors or initialization dependencies, but its contents are outside the requested source range.
- The file continues no further after line 10719, so any missing semicolon, macro expansion issue, or initializer registration omission must be resolved by macro definitions and included headers rather than later code in this file.
