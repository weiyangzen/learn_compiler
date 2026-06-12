# Chunk Research: chunk_cc759daa2964_0003

Source path: `sources/valgrind/coregrind/m_syswrap/syswrap-linux.c`
Line range: 14082-14910

## Scope

This chunk is the final section of the Linux syscall wrapper source. It begins inside `POST(sys_bpf)`, then defines wrappers for newer Linux syscalls and compatibility cases: `copy_file_range`, protection keys, `io_pgetevents`, `pkey_mprotect`, `io_uring_*`, `execveat`, `close_range`, `openat2`, `pidfd_*`, mount API syscalls, `userfaultfd`, and `ustat`. It ends by undefining the `PRE` and `POST` macros, closing the `VGO_linux` conditional, and closing the file.

The code is syscall-interposition logic, not the syscall implementations themselves. Its main jobs are to describe register and memory accesses to Valgrind tools, block or emulate selected calls, rewrite selected arguments, track file descriptors, and notify core/tool state after successful syscalls.

## APIs And Wrappers

- `POST(sys_bpf)` handles post-call memory writes and returned file descriptors for eBPF commands. It marks output fields for get-next-id, map lookup, map next-key, program load/test-run/query, object info, BTF load, task fd query, and lookup-and-delete. Commands returning fds use `POST_newFd_RES`, `ML_(fd_allowed)`, `VG_(close)`, `SET_STATUS_Failure(VKI_EMFILE)`, and `ML_(record_fd_open_nameless)`.
- `PRE(sys_copy_file_range)` validates source and destination fds with `ML_(fd_allowed)` and marks optional `off_in`/`off_out` pointers as read.
- `PRE(sys_pkey_alloc)`, `PRE(sys_pkey_free)`, and `PRE/POST(sys_pkey_mprotect)` implement Valgrind's no-protection-key policy. Allocation always fails with `ENOSPC` unless flags are nonzero, free always fails with `EINVAL`, and `pkey_mprotect` only delegates to normal mprotect handling for pkey `-1`.
- `PRE/POST(sys_io_pgetevents)` delegate to shared AIO helpers, adding the extra signal-set argument used by `io_pgetevents`.
- `PRE/POST(sys_io_uring_setup)`, `PRE/POST(sys_io_uring_enter)`, and `PRE/POST(sys_io_uring_register)` describe io_uring argument memory, fd results, and blocking-syscall sigmask handling.
- `PRE(sys_execveat)` implements path resolution, flag validation, dirfd validation, `AT_EMPTY_PATH` handling, and `AT_SYMLINK_NOFOLLOW` checks before delegating to generic execve handling with `EXECVEAT`.
- `PRE/POST(sys_close_range)` executes the host `close_range` syscall directly from the pre-wrapper and updates Valgrind fd tracking after success.
- `PRE/POST(sys_openat2)` validates `open_how`, prevents writes to the running client executable where possible, handles Valgrind-provided `/proc/self/cmdline` and `/proc/self/auxv` fake files, rewrites `/proc/self/exe` opens to `VG_(resolved_exename)`, and records opened fds by name.
- `PRE/POST(sys_pidfd_open)` and `PRE/POST(sys_pidfd_getfd)` trace pidfd syscalls and track returned fds.
- `PRE/POST(sys_open_tree)`, `PRE(sys_move_mount)`, `PRE/POST(sys_fsopen)`, `PRE/POST(sys_fsmount)`, `PRE(sys_fsconfig)`, and `PRE/POST(sys_fspick)` cover Linux's newer mount API. They mostly validate path strings, relative-dir fds, and returned fds.
- `PRE/POST(sys_userfaultfd)` tracks returned userfaultfd descriptors.
- `PRE/POST(sys_ustat)` marks the `struct vki_ustat` output buffer.

## Control Flow

Most wrappers follow Valgrind's normal pre/post pattern:

1. `PRE` wrappers print syscall traces when enabled and call `PRE_REG_READ*` to describe scalar register inputs.
2. They use `PRE_MEM_READ`, `PRE_MEM_WRITE`, or `PRE_MEM_RASCIIZ` for pointed-to buffers that the real kernel will read or write.
3. They may reject impossible or unsupported cases by setting `status` through `SET_STATUS_Failure`, or complete a syscall themselves by setting `SET_STATUS_from_SysRes`.
4. `POST` wrappers run only after successful syscalls unless the pre-wrapper requested `SfPostOnFail`; they mark actual written memory with `POST_MEM_WRITE` and update fd tracking for returned or closed descriptors.

There are several notable control-flow deviations:

- `POST(sys_bpf)` is a large switch on `ARG1`, the bpf command. Some cases have no post-work, some mark output memory, and fd-returning cases perform fd admission and tracking. Map lookup cases call `bpf_map_get_sizes` again because the pre-wrapper has no local state channel into the post-wrapper.
- `PRE(sys_pkey_alloc)` and `PRE(sys_pkey_free)` never allow the real syscall to execute successfully. This makes protection keys appear unsupported under Valgrind.
- `PRE(sys_pkey_mprotect)` either rejects non-`-1` pkeys or rewrites normalized mprotect arguments after `handle_sys_mprotect`; `POST(sys_pkey_mprotect)` always notifies core/tool state for the final address, length, and protection.
- `PRE(sys_io_uring_enter)` marks the call may-block and requests post handling on failure so `blocking_syscall_sigmask_post` can free any temporary sanitized sigmask.
- `PRE(sys_execveat)` returns early for unsupported syscall numbers, invalid path pointers, bad dirfds, invalid flags, and symlink/no-follow errors. On the path that reaches `handle_pre_sys_execve`, control may not return if exec succeeds; if it returns, the wrapper frees any allocated absolute path.
- `PRE(sys_close_range)` directly performs `VG_(do_syscall3)(__NR_close_range, ...)` instead of letting the generic syscall path do it. When debug logging is active and the requested range includes stderr, it splits the close into ranges that preserve fd 2 unless only fd 2 was requested.
- `PRE(sys_openat2)` has several special exits: writes to the client executable fail with `ETXTBSY`; `/proc/self/cmdline` and `/proc/self/auxv` are served by duping Valgrind-created fake fds; `/proc/self/exe` may be rewritten to `VG_(resolved_exename)` before the real syscall.

## State And Data Effects

- Memory-definedness state is updated through `PRE_MEM_*` and `POST_MEM_WRITE` for syscall arguments and outputs. Important output buffers include bpf attr fields, AIO event arrays, io_uring parameter offsets, exec path strings, `ustat` buffers, and several mount/open path strings.
- File descriptor tracking is updated for fd-returning syscalls through `ML_(record_fd_open_nameless)` or `ML_(record_fd_open_with_given_name)` when `VG_(clo_track_fds)` is enabled. Admission is checked with `ML_(fd_allowed)`; disallowed result fds are closed and converted to `EMFILE`.
- `close_range` mutates fd tracking in bulk. If the requested range reaches or exceeds `VG_(fd_hard_limit)`, `ML_(record_fd_close_range)` closes tracked fds from the start point without iterating to `~0U`; otherwise the post-wrapper records individual fd closes.
- Protection-key state is intentionally absent. Since `pkey_alloc` cannot succeed, every non-`-1` pkey is considered invalid in `pkey_mprotect`.
- `pkey_mprotect` changes core/tool memory protection state by calling `ML_(notify_core_and_tool_of_mprotect)` after a successful syscall.
- `io_uring_enter` may allocate a temporary sanitized signal mask in the pre-wrapper and stores its pointer back into `ARG5`; the post-wrapper frees that temporary pointer.
- `execveat` may allocate `abs_path` with `VG_(malloc)` to combine a resolved dirfd path and relative filename; it frees that buffer only if exec did not replace the process.
- `openat2` may rewrite `ARG2` from a client-provided `/proc/self/exe` path to `VG_(resolved_exename)`, which affects both the actual syscall path and the name recorded in the post-wrapper.

## Dependencies

- Wrapper macros and syscall state: `PRE`, `POST`, `ARG*`, `SARG*`, `RES`, `SUCCESS`, `status`, `flags`, `PRINT`, `PRE_REG_READ*`, `PRE_MEM_READ`, `PRE_MEM_WRITE`, `PRE_MEM_RASCIIZ`, `POST_MEM_WRITE`, `POST_newFd_RES`, `SET_STATUS_Failure`, `SET_STATUS_Success`, and `SET_STATUS_from_SysRes`.
- Valgrind fd helpers: `ML_(fd_allowed)`, `ML_(fd_at_check_allowed)`, `ML_(record_fd_open_nameless)`, `ML_(record_fd_open_with_given_name)`, `ML_(record_fd_close)`, and `ML_(record_fd_close_range)`.
- Valgrind core functions and globals: `VG_(close)`, `VG_(dup)`, `VG_(lseek)`, `VG_(do_syscall3)`, `VG_(mk_SysRes_Success)`, `VG_(debugLog_getLevel)`, `VG_(clo_track_fds)`, `VG_(fd_hard_limit)`, `VG_(log_output_sink)`, `VG_(xml_output_sink)`, `VG_(cl_cmdline_fd)`, `VG_(cl_auxv_fd)`, `VG_(resolved_exename)`, `VG_(resolve_filename)`, `VG_(realpath)`, `VG_(stat)`, `VG_(getpid)`, `VG_(malloc)`, `VG_(free)`, and string helpers.
- Shared helpers outside this chunk: `bpf_map_get_sizes`, `common_pre_io_getevents`, `common_post_sys_io_events`, `blocking_syscall_sigmask_pre`, `blocking_syscall_sigmask_post`, `handle_sys_mprotect`, `ML_(notify_core_and_tool_of_mprotect)`, and `handle_pre_sys_execve`.
- Linux/VKI ABI definitions: bpf command constants and `union vki_bpf_attr`, `struct vki_open_how`, `struct vki_io_uring_params`, io_uring registration constants, `struct vki_iovec`, `struct vki__aio_sigset`, `struct vki_ustat`, `VKI_AT_FDCWD`, `VKI_AT_EMPTY_PATH`, `VKI_AT_SYMLINK_NOFOLLOW`, `VKI_CLOSE_RANGE_CLOEXEC`, `VKI_RESOLVE_IN_ROOT`, `VKI_RESOLVE_NO_MAGICLINKS`, `VKI_O_WRONLY`, `VKI_O_RDWR`, and errno constants.
- The chunk also depends on platform conditional state: `__NR_execveat` may be absent, and the final `#endif` shows the entire range is inside `defined(VGO_linux)`.

## Risks And Invariants

- The line range starts mid-function. The visible `POST(sys_bpf)` logic depends on the preceding `PRE(sys_bpf)` checks, local bpf helper declarations, and bpf command coverage outside this chunk.
- `bpf_map_get_sizes` parses `/proc/<pid>/fdinfo/<fd>` and can fail. If it fails in post-handling, Valgrind will not mark the returned bpf value or key memory as written, even though the kernel may have written it.
- `POST(sys_bpf)` marks `attr->test.data_out` using `attr->test.data_size_out` after the syscall. This matches kernel output sizing, but it relies on the attr struct being safely dereferenceable and consistent after the call.
- `BPF_PROG_LOAD` marks `log_buf` written if any of `log_level`, `log_size`, or `log_buf` is nonzero; `BPF_BTF_LOAD` only checks `btf_log_level` in post. This asymmetry may be intentional kernel behavior or a coverage gap.
- `copy_file_range` checks both fds with `fd_allowed`, but the diagnostic string for `ARG3` says `copy_file_range(fd_in)` instead of `fd_out`.
- Protection-key wrappers deliberately diverge from kernels with pkey support. This is an invariant for Valgrind compatibility, not a syscall fidelity bug.
- `PRE(sys_io_uring_setup)` reads only up to `offsetof(struct vki_io_uring_params, sq_off)` before the syscall, while `POST` marks the sq/cq offset block. Fields after that offset are not described here unless other chunks or kernel behavior covers them.
- `PRE(sys_io_uring_register)` handles only a subset of registration opcodes and does not validate the ring fd. Newer io_uring opcodes may need additional memory descriptions.
- `PRE(sys_execveat)` returns early without freeing `abs_path` in some branches after possible allocation is avoided by ordering today. Future edits that allocate earlier could introduce leaks on early returns.
- `AT_SYMLINK_NOFOLLOW` is implemented with `VG_(stat)`, then checks `VKI_S_ISLNK(statbuf.mode)`. If `VG_(stat)` follows symlinks like POSIX `stat`, this may not reliably identify a symlink path; cross-checking against intended Valgrind behavior is needed before changing it.
- `close_range` assumes Valgrind's log and XML output fds are above `fd_hard_limit` or disabled. The assertions enforce that internal fds are not accidentally closed by client requests.
- `POST(sys_close_range)` records closes based on original `ARG1` and adjusted `last`. It skips fd 2 when debug logging is active, mirroring the split close behavior in `PRE`.
- `openat2` client-executable write prevention is explicitly incomplete for some `RESOLVE_*` combinations. The comment notes possible wrong errno for cases such as `RESOLVE_NO_XDEV` and `RESOLVE_BENEATH`.
- `openat2` unconditionally marks `how` as `sizeof(struct vki_open_how)` even though `ARG4` is the caller-provided size and may be smaller. This is a deliberate simplification but can over-describe reads for older or invalid ABI sizes.
- `PRE(sys_pidfd_open)` only prints and does not call `PRE_REG_READ*`, unlike most wrappers. If intentional, it relies on syscall table metadata or other machinery; otherwise it is a missing argument-read declaration.
- `fsconfig` uses `PRE_REG_READ5` but prints `SARG6` for the fifth logical syscall argument. This may reflect architecture argument numbering context or may be a typo worth checking against neighboring chunks and syscall table wiring.
- The mount API wrappers validate names and fds but generally do not validate all flag values or command-specific payload shapes. `fsconfig` even notes that value checking by `FSCONFIG_*` command is not implemented.

## Unresolved Cross-Chunk References

- The beginning of `POST(sys_bpf)` and all of `PRE(sys_bpf)` are before line 14082. Whole-file research must merge this post-switch with the earlier bpf command validation and helper definitions.
- `bpf_obj_get_info_size`, `bpf_map_get_sizes`, and the rest of bpf fdinfo parsing are defined in the preceding bpf wrapper section and are only referenced here.
- The generic syscall registration table that maps Linux syscall numbers to these wrappers is outside this line range, so this chunk alone cannot prove which architectures use each wrapper.
- `handle_pre_sys_execve` is defined in generic syswrap code and contains the actual argv/envp validation, tracing, child setup, and exec handoff. This chunk only prepares the `execveat` path and flags.
- `handle_sys_mprotect` and `ML_(notify_core_and_tool_of_mprotect)` live outside the chunk and define the full address-space invariants for `pkey_mprotect`.
- `ML_(fd_at_check_allowed)` and fd tracking helpers live in generic syswrap code; this chunk only shows their Linux call sites.
- `FUSE_COMPATIBLE_MAY_BLOCK` is a macro from `priv_types_n_macros.h`; this chunk shows uses in `close_range` and `ustat` but not the sim-hint policy itself.
- The file ends immediately after this chunk, but broader behavior depends on headers, VKI ABI definitions, platform syscall tables, and neighboring architecture-specific wrappers.
