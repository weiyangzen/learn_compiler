# Chunk Research: chunk_4a6806fe6473_0002

Source path: `sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interceptors.inc`
Line range: 7255-10719

## Scope

This chunk is the final large body of common sanitizer interceptors in `sanitizer_common_interceptors.inc`, plus the `InitializeCommonInterceptors()` registration sequence. The chunk starts inside the `SANITIZER_INTERCEPT_WCSLEN` block, after the `wcslen` interceptor's opening lines, and ends at the closing brace of `InitializeCommonInterceptors()`.

The dominant pattern is platform/feature-gated wrappers around libc, BSD, NetBSD, FreeBSD, Linux, and crypto/hash helper APIs. Each wrapper enters sanitizer interceptor context, marks input memory as read, delegates to the real libc/kernel-facing function, then marks output memory or file descriptor state as initialized/acquired/released.

## APIs Covered

Wide-character and transform APIs:

- `wcslen`, `wcsnlen`, `wcscat`, `wcsncat`, `wcsdup`
- `strxfrm`, `strxfrm_l`, `__strxfrm_l`, `wcsxfrm`, `wcsxfrm_l`, `__wcsxfrm_l`

User/group, path, file handle, and filesystem APIs:

- `acct`, `user_from_uid`, `uid_from_user`, `group_from_gid`, `gid_from_group`
- `access`, `faccessat`, `getgrouplist`, `getgroupmembership`
- `readlink`, `readlinkat`, `name_to_handle_at`, `open_by_handle_at`
- `getmntinfo`, `getvfsstat`, `statvfs1`, `fstatvfs1`, `getfsent`, `getfsspec`, `getfsfile`
- `fdevname`, `fdevname_r`, `freadlink`

String and BSD utility APIs:

- `strlcpy`, `strlcat`, `devname`, `devname_r`, `fgetln`, `strmode`
- tty/protocol/network database APIs: `getttyent`, `getttynam`, `setttyentpath`, `getprotoent`, `getprotobyname`, `getprotobynumber`, and reentrant protoent variants
- netent APIs: `getnetent`, `getnetbyname`, `getnetbyaddr`
- regex APIs: `regcomp`, `regexec`, `regerror`, `regfree`, `regnsub`, `regasub`
- `fts_open`, `fts_read`, `fts_children`, `fts_set`, `fts_close`
- `vis`/`unvis` family: `vis`, `nvis`, `strvis`, `stravis`, `strnvis`, `strvisx`, `strnvisx`, `strenvisx`, `svis`, `snvis`, `strsvis`, `strsnvis`, `strsvisx`, `strsnvisx`, `strsenvisx`, `unvis`, `strunvis`, `strnunvis`, `strunvisx`, `strnunvisx`
- `StringList` APIs: `sl_init`, `sl_add`, `sl_find`, `sl_free`
- constant database APIs: `cdbr_*`, `cdbw_*`

Memory mapping, stdio, process, random, and search/sort APIs:

- `mmap`, `munmap`, `mprotect`, `mmap64`
- `setvbuf`, `setbuf`, `setbuffer`, `setlinebuf`
- `popen`, `popenve`, `pclose`
- `funopen`, `funopen2` and local callback wrappers for their read/write/seek/flush/close callbacks
- `getrandom`, `getentropy`, `arc4random_buf`, `arc4random_addrandom`
- `qsort_r`, `qsort`, `bsearch`
- `fseek`, `fseeko`, `ftell`, `ftello`, `rewind`, `fgetpos`, `fsetpos`

System control, OS, and platform-specific APIs:

- `sysctl`, `sysctlbyname`, `sysctlnametomib`, `asysctl`, `asysctlbyname`, `sysctlgetmibinfo`
- `nl_langinfo`, `modctl`, `strtonum`, `fparseln`, `strtoi`, `strtou`
- Capsicum APIs: `cap_rights_*`, `cap_ioctls_*`
- `sigaltstack`, `procctl`, `uname`, `__xuname`, `argp_parse`, `cpuset_getaffinity`
- vector I/O additions: `preadv2`, `pwritev2`
- reentrant service database APIs: `getservent_r`, `getservbyname_r`, `getservbyport_r`

Digest/hash APIs:

- `mi_vector_hash`
- SHA1: `SHA1Init`, `SHA1Update`, `SHA1Final`, `SHA1Transform`, `SHA1End`, `SHA1File`, `SHA1FileChunk`, `SHA1Data`
- MD4: `MD4Init`, `MD4Update`, `MD4Final`, `MD4End`, `MD4File`, `MD4Data`
- RMD160: `RMD160Init`, `RMD160Update`, `RMD160Final`, `RMD160Transform`, `RMD160End`, `RMD160File`, `RMD160FileChunk`, `RMD160Data`
- MD2: `MD2Init`, `MD2Update`, `MD2Final`, `MD2End`, `MD2File`, `MD2Data`

## Control Flow

Most interceptors follow a four-step flow:

1. Declare `void *ctx` and call `COMMON_INTERCEPTOR_ENTER(ctx, function, args...)`.
2. Validate observable input memory with `COMMON_INTERCEPTOR_READ_RANGE`, `COMMON_INTERCEPTOR_READ_STRING`, `COMMON_INTERCEPTOR_FD_ACCESS`, or helper routines such as `read_iovec`.
3. Call the underlying implementation through `REAL(function)`, `WRAP(function)`, `COMMON_INTERCEPTOR_BLOCK_REAL(function)`, or internal fallbacks when the sanitizer runtime is not initialized.
4. Mark outputs as initialized using `COMMON_INTERCEPTOR_WRITE_RANGE`, `COMMON_INTERCEPTOR_COPY_STRING`, `COMMON_INTERCEPTOR_INITIALIZE_RANGE`, file metadata/file descriptor hooks, or helper routines such as `write_iovec`.

Several interceptors have non-trivial local control flow:

- `strlcat` computes the bounded destination length, reads the existing destination string, then delegates the append operation through `WRAP(strlcpy)(dst + len, src, size - len)`.
- `mmap`, `mmap64`, and `mprotect` check `common_flags()->detect_write_exec` and call `ReportMmapWriteExec`; `mmap`/`munmap`/`mprotect` use internal syscalls while the interceptor runtime is uninitialized.
- `name_to_handle_at` and `open_by_handle_at` reinterpret `struct file_handle *` as `__sanitizer_file_handle *` to model variable-length `f_handle` payloads based on `handle_bytes`.
- `sysctl` and related APIs read length pointers before the real call and only mark old output buffers when the call succeeds.
- `modctl` dispatches on operation constants and handles load/unload/stat/exists shapes differently; `modctl_stat` preserves the pre-call iovec length to bound the post-call write range.
- `funopen` and `funopen2` allocate wrapped cookie structs, replace user callbacks with local wrappers, and free the wrapped cookie in wrapped close callbacks.
- `getrandom` chooses blocking or non-blocking real-call handling based on a local `GRND_NONBLOCK` constant.
- `qsort_r` wraps the comparator through a parameter struct, pre-runs adjacent comparator calls to expose memory issues, then marks the sorted array written.
- `qsort` has two implementations depending on `SANITIZER_INTERCEPT_QSORT_R`: either delegates to wrapped `qsort_r`, or uses thread-local comparator/element-size state and handles recursive/interposable qsort calls.
- `bsearch` wraps the key in a parameter struct so its comparator can recover the original user key while matching libc's comparator ABI.
- `InitializeCommonInterceptors()` constructs the POSIX metadata map, initializes memintrinsic interceptors, then invokes every `INIT_*` macro from earlier chunks and this chunk.

## State and Memory Modeling

Persistent/global state visible in this chunk:

- `interceptor_metadata_map` is placement-new initialized inside `InitializeCommonInterceptors()` under `SI_POSIX`.
- `funopen`/`funopen2` allocate `WrappedFunopenCookie`/`WrappedFunopen2Cookie` with `InternalAlloc`; wrapped close callbacks free them with `InternalFree`.
- The fallback `qsort` interceptor stores comparator and element size in `THREADLOCAL` variables `qsort_compar` and `qsort_size`.
- FILE-related interceptors use metadata state through `COMMON_INTERCEPTOR_FILE_OPEN`, `COMMON_INTERCEPTOR_FILE_CLOSE`, `GetInterceptorMetadata`, `DeleteInterceptorMetadata`, and `unpoison_file`.
- FD-related interceptors update logical descriptor state with `COMMON_INTERCEPTOR_FD_ACCESS`, `COMMON_INTERCEPTOR_FD_ACQUIRE`, and `COMMON_INTERCEPTOR_FD_RELEASE`.

Memory initialization patterns:

- String inputs are usually read through `internal_strlen(...) + 1` or bounded variants such as `internal_strnlen`.
- Struct outputs are marked with sanitizer layout constants such as `struct_regex_sz`, `struct_FTS_sz`, `struct_FTSENT_sz`, `struct_statvfs_sz`, `struct_statfs_sz`, `struct_ttyent_sz`, `struct_fstab_sz`, `struct_stack_t_sz`, and digest context sizes.
- Hash/digest update functions read input data and context, call the real function, then write the context or digest output.
- Reentrant database functions write the `result` pointer and then initialize either the result struct and scratch buffer or protocol entry graph through helper functions.
- `qsort`/`qsort_r` intentionally avoid requiring the full array to be initialized before sorting, but mark the whole array initialized afterward because libc implementations may move padding or temporary-buffer bytes into final elements.

## Dependencies

This chunk depends heavily on macro and helper definitions outside the line range:

- Interceptor framework macros: `INTERCEPTOR`, `REAL`, `WRAP`, `COMMON_INTERCEPTOR_ENTER`, `COMMON_INTERCEPT_FUNCTION`, `COMMON_INTERCEPT_FUNCTION_GLIBC_VER_MIN`, `COMMON_INTERCEPTOR_READ_RANGE`, `COMMON_INTERCEPTOR_WRITE_RANGE`, `COMMON_INTERCEPTOR_INITIALIZE_RANGE`, `COMMON_INTERCEPTOR_BLOCK_REAL`, and `COMMON_INTERCEPTOR_NOTHING_IS_INITIALIZED`.
- Internal libc/syscall helpers: `internal_strlen`, `internal_strnlen`, `internal_wcslen`, `internal_wcsnlen`, `internal_mmap`, `internal_munmap`, `internal_mprotect`, `internal_sysctl`, `internal_sysctlbyname`, and `internal_uname`.
- Range helpers from earlier chunks: `read_iovec`, `write_iovec`, `StrtolFixAndCheck`, `unpoison_file`, `MprotectMallocZones`, and file metadata helpers.
- Platform layout constants and sanitizer structs, including `__sanitizer_FILE`, `__sanitizer_iovec`, `__sanitizer_file_handle`, `__sanitizer_protoent`, `__sanitizer_netent`, `__sanitizer_regmatch`, `__sanitizer_cap_rights_t`, `__sanitizer_cdbr`, `__sanitizer_cdbw`, and `__sanitizer_servent`.
- Build-time feature macros such as `SANITIZER_INTERCEPT_*`, `SANITIZER_NETBSD`, `SANITIZER_LINUX`, `SANITIZER_INTERCEPT_QSORT_R`, and `SI_POSIX`.
- This chunk includes `sanitizer_common_interceptors_netbsd_compat.inc` immediately before the namespace declaration and initialization function.

## Risks and Edge Cases

- The chunk starts at line 7255 inside an already-open `SANITIZER_INTERCEPT_WCSLEN` block, so the opening preprocessor condition and function prologue for `wcslen` must be read from the previous chunk.
- Many output ranges depend on libc return contracts. Incorrect success checks can cause false positives, false negatives, or sanitizer reads from invalid pointers. Examples include `getgrouplist` checking `!res`, `regex` checking `!res`, and digest/file helpers relying on non-null returned buffers.
- Several bounded-string interceptors write `ret + 1` or `len + 1` bytes even for APIs whose return values can exceed destination capacity or report required length. The comments around `nvis`, `strnvis`, and related functions acknowledge interface-specific null-termination complications.
- `strlcpy` computes `size - 1` inside `Min(internal_strnlen(src, size), size - 1) + 1`; if `size` is zero, unsigned underflow is possible in the expression, though the enclosing macro or platform semantics may mitigate this outside the visible chunk.
- `name_to_handle_at` reads `handle_bytes` before the real call and later writes a variable-length handle. If the user-provided `struct file_handle` storage is malformed, the interceptor's modeling follows the struct's length field.
- `modctl_stat` writes to `iov->iov_base` using `Min(iov_len, iov->iov_len)` after the call but only reads the iovec struct before the call. The post-call `iov->iov_len` value is trusted for the bound.
- `cap_rights_is_valid` calls `REAL(cap_rights_is_valid(rights))`, which is syntactically unusual compared with the rest of the file's `REAL(name)(args)` pattern and may rely on macro behavior or be a latent typo.
- `INIT_PROCCTL` in `InitializeCommonInterceptors()` appears without a trailing semicolon before `INIT_UNAME;`. This is only valid if the macro expansion itself supplies sufficient syntax; otherwise it is a compile-time hazard visible in the chunk.
- `getservbyname_r` uses `COMMON_INTERCEPTOR_READ_STRING(ctx, name, internal_strlen(name));` without a null check for `name`, unlike many neighboring string interceptors.
- Callback wrappers for `funopen`, `funopen2`, `qsort`, `qsort_r`, and `bsearch` unpoison parameters but largely trust user callbacks. Bugs in callback memory contracts may be surfaced at callback time rather than at wrapper entry.
- `fts_open` contains an explicit TODO for handling the `compar` callback, so comparator memory behavior for FTS sorting is not modeled here.

## Unresolved Cross-Chunk References

- The precise semantics of `COMMON_INTERCEPTOR_*` macros, `REAL`, `WRAP`, `INIT_*`, and `INTERCEPTOR` are defined earlier or in included headers, not in this line range.
- The previous chunk contains the start of the `wcslen` interceptor and likely the `#if SANITIZER_INTERCEPT_WCSLEN` guard.
- All `INIT_*` names called in `InitializeCommonInterceptors()` before `INIT_WCSLEN` refer to interceptors defined in earlier chunks.
- `InitializeMemintrinsicInterceptors()` is declared here but implemented elsewhere.
- `sanitizer_common_interceptors_netbsd_compat.inc` is included but not expanded in this report; any interceptors or macros it contributes are cross-file dependencies.
- Sanitizer struct sizes and layout constants come from sanitizer platform headers and are essential for interpreting the read/write ranges but are not defined in this chunk.
- Internal syscall fallbacks and runtime state checks rely on sanitizer runtime initialization code outside this file.
