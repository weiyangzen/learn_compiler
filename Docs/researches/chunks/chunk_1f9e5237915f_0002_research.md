# Chunk Research: chunk_1f9e5237915f_0002

Source: `sources/valgrind/coregrind/m_syswrap/syswrap-linux.c`
Line range: 7572-14081

## Scope

This chunk starts inside `PRE(sys_fcntl)` and ends at the first cases of `POST(sys_bpf)`. It covers the tail of `fcntl`, all of `fcntl64`, the full Linux `ioctl` pre/post wrappers, socket option and mmsg helper functions, small ptrace/kcmp helpers, and most of the eBPF pre-wrapper.

## APIs Covered

- `PRE(sys_fcntl)` tail and `POST(sys_fcntl)`: validates lock-owner commands, fd duplication, `F_GETOWN_EX`, `F_GETLK`, OFD lock variants, and arch-specific 64-bit flock commands.
- `PRE(sys_fcntl64)` and `POST(sys_fcntl64)`: 32-bit-oriented `fcntl64` variant with similar fd, lock, owner, and duplicate-fd handling.
- `PRE(sys_ioctl)` and `POST(sys_ioctl)`: very large request dispatcher for terminal, socket/network, ethtool, tun/tap, sound, RTC, loop/block/scsi/cdrom/framebuffer/parallel/console/VT/USB/I2C/wireless/Android ashmem/binder/Bluetooth/DRM/KVM/Xen/Lustre/V4L2/media/serial/perf/PPS/PTP/userfaultfd/procmap/input-event ioctls.
- `ML_(linux_PRE_sys_getsockopt)` / `ML_(linux_POST_sys_getsockopt)`: validates `getsockopt` output buffers and special SCTP address-list buffers.
- `ML_(linux_PRE_sys_setsockopt)`: validates `setsockopt` input buffers, with special `SOL_SOCKET/SO_ATTACH_FILTER` handling to avoid padding false positives while checking pointed-to BPF filter instructions.
- `ML_(linux_PRE_sys_recvmmsg)` / `ML_(linux_POST_sys_recvmmsg)`: loops over `mmsghdr` arrays and delegates message header checks to generic recvmsg helpers.
- `ML_(linux_PRE_sys_sendmmsg)` / `ML_(linux_POST_sys_sendmmsg)`: loops over `mmsghdr` arrays and delegates sendmsg checks.
- `ML_(linux_POST_traceme)`: records `ThreadState::ptrace = VKI_PT_PTRACED`.
- `ML_(linux_PRE_getregset)`, `ML_(linux_PRE_setregset)`, `ML_(linux_POST_getregset)`: ptrace regset iovec validation and output marking.
- `PRE(sys_kcmp)`: varies register-read arity by `KCMP_*` comparison type.
- `bpf_map_get_sizes`, `bpf_obj_get_info_size`: helper functions that parse `/proc/<pid>/fdinfo/<fd>` to infer eBPF key/value or object-info sizes.
- `PRE(sys_bpf)`: handles many eBPF commands up through `BPF_MAP_FREEZE`.
- `POST(sys_bpf)` begins at line 14072 but this chunk only includes its local declarations and first two case labels.

## Control Flow

`fcntl`/`fcntl64` use `switch (ARG2)` to classify commands by whether `ARG3` is ignored, scalar, a `flock` pointer, or a `vki_f_owner_ex` pointer. Blocking lock commands set `SfMayBlock`. All commands except `F_GETFD` are checked through `ML_(fd_allowed)`, while `F_GETFD` only blocks Valgrind-reserved descriptors and descriptors past `fd_soft_limit` to avoid unwanted bad-fd warnings.

`POST(sys_fcntl)` and `POST(sys_fcntl64)` mark duplicate fd results with `POST_newFd_RES`, close results outside Valgrind's fd policy, and record open fds when `VG_(clo_track_fds)` is enabled. They also mark output fields for owner and lock queries.

`PRE(sys_ioctl)` first marks the syscall as maybe blocking and truncates `ARG2` to `UInt`. It has an early switch for requests that do not use `ARG3`; all others go through a second, massive request-specific switch. Each case records register usage and then describes user memory as read, written, or both using `PRE_MEM_READ`, `PRE_MEM_WRITE`, `PRE_FIELD_READ`, `PRE_FIELD_WRITE`, and `PRE_MEM_RASCIIZ`. Unknown requests fall back to event-ioctl variable-length handling or `ML_(PRE_unknown_ioctl)`.

`POST(sys_ioctl)` allows either success or the special failed `DRM_IOCTL_VERSION` path. It first handles Android GPU kernel-variant quirks, then mirrors the request dispatcher to mark actual kernel outputs defined with `POST_MEM_WRITE` or `POST_FIELD_WRITE`. Unknown requests fall back to event-ioctl return-size handling or `ML_(POST_unknown_ioctl)`.

Socket helper functions are array/buffer walkers. `recvmmsg` and `sendmmsg` iterate over `arg3` messages, build diagnostic names with `VG_(sprintf)`, and call generic recvmsg/sendmsg helpers for each element. `getsockopt` uses shared buffer-and-length helpers and adds SCTP address-array handling.

`PRE(sys_bpf)` switches on command `ARG1`, validates the visible fields of `union vki_bpf_attr`, checks referenced fds with `ML_(fd_allowed)` when the command depends on fd ownership, and uses `/proc` fdinfo helpers for dynamic map key/value and info-struct sizes.

## State and Side Effects

- `*flags` is updated with `SfMayBlock` for `ioctl` and blocking `fcntl` locks.
- `*flags` is updated with `SfPostOnFail` for `DRM_IOCTL_VERSION` so a temporary allocation is freed even if the syscall fails.
- `ARG2` is normalized to `UInt` in `sys_ioctl`.
- `ARG3` is rewritten for `DRM_IOCTL_VERSION`: pre-handler copies the user `vki_drm_version` into `struct vg_drm_version_info`, passes the kernel a private copy, then post-handler restores the original pointer, copies data back, and frees the temporary allocation.
- File descriptor state is updated for `fcntl` fd duplication, `SYNC_IOC_MERGE`, some DRM fd-producing ioctls, and bpf fd validation paths.
- DRM GEM mmap ioctls notify core/tool memory mapping state through `ML_(notify_core_and_tool_of_mmap)` after validating returned client addresses.
- `ML_(linux_POST_traceme)` mutates thread ptrace state.
- BPF helper functions open/read `/proc/<pid>/fdinfo/<fd>` using Valgrind wrappers to infer runtime object sizes.

## Dependencies

This chunk depends heavily on Valgrind syscall-wrapper infrastructure: `PRE/POST`, `ARGn`, `RES`, `SUCCESS`, `FAILURE`, `PRINT`, `PRE_REG_READ*`, `PRE_MEM_*`, `POST_MEM_WRITE`, `PRE_FIELD_*`, `POST_FIELD_WRITE`, `SET_STATUS_Failure`, `SfMayBlock`, and `SfPostOnFail`.

It uses many Linux ABI mirror types and constants under the `vki_`/`VKI_` namespace, including terminal, network, ALSA/OSS, USB, I2C, DRM, KVM, Xen, V4L2, media, PTP, PPS, userfaultfd, procmap, and BPF structures. Architecture and platform conditionals include `VGP_x86_linux`, `VGP_mips64_linux`, Android variants, and `ENABLE_XEN`.

It also depends on helper APIs outside this chunk: `ML_(fd_allowed)`, `ML_(record_fd_open_named)`, `ML_(record_fd_open_nameless)`, `ML_(PRE_unknown_ioctl)`, `ML_(POST_unknown_ioctl)`, `ML_(buf_and_len_pre_check)`, `ML_(buf_and_len_post_check)`, `ML_(generic_PRE_sys_recvmsg)`, `ML_(generic_POST_sys_recvmsg)`, `ML_(generic_PRE_sys_sendmsg)`, `ML_(safe_to_deref)`, `ML_(valid_client_addr)`, `pre_asciiz_str`, and `container_of`.

## Risks and Notes

- The chunk begins mid-`PRE(sys_fcntl)`, so the earlier `fcntl` command groups are outside this report.
- `PRE(sys_fcntl64)` has no visible default warning/failure case in this chunk, unlike `PRE(sys_fcntl)`.
- `POST(sys_fcntl)` uses `PRE_FIELD_WRITE` in the `F_GETLK64` post path, which looks inconsistent with surrounding `POST_FIELD_WRITE` usage.
- `PRE(sys_ioctl)` directly dereferences many user-provided structures to discover nested pointers, lengths, or modes. Some cases guard with `ARG3` or `ML_(safe_to_deref)`, but many do not, which makes correctness depend on wrapper macro behavior and prior checks.
- `SYNC_IOC_FILE_INFO` pre-handling computes nested fence-info size with `sizeof(sizeof(struct vki_sync_fence_info))`, which appears suspicious because it sizes a `sizeof` expression rather than the structure.
- Several comments acknowledge incomplete or blunt handling, including Android GPU ioctl post-painting, CDROM ioctl argument uncertainty, SIOCGIFCONF TODOs, and media link arrays whose target size cannot be inferred.
- `VKI_DRM_IOCTL_I915_GEM_MMAP` reads `"flags"` from `&data->size` with `sizeof(data->flags)`, which looks like a field-address typo.
- `VKI_DRM_IOCTL_GET_UNIQUE` post-handling writes `sizeof(data->unique_len)` bytes at `data->unique`, while pre-handling used `data->unique_len`; that mismatch may under-mark the actual output buffer.
- Some post paths use kernel-modified lengths or counts without the same upper bounds used in pre paths, for example PTP sample arrays and V4L2 plane/control loops.
- `bpf_map_get_sizes` and `bpf_obj_get_info_size` return early on read failure without closing `proc_fd`, which is a small descriptor-leak risk in wrapper-side helper logic.
- `PRE(sys_bpf)` validates command-specific fields rather than the full `union vki_bpf_attr`; this avoids padding false positives but requires each new BPF command to be modeled explicitly.

## Unresolved Cross-Chunk References

- The start of `PRE(sys_fcntl)` is before line 7572, so complete `fcntl` command classification requires the previous chunk.
- `POST(sys_bpf)` continues after line 14081, so the final eBPF output marking, fd tracking, and command coverage are unresolved in this chunk.
- Syscall table entries and higher-level socketcall/direct-syscall call sites for the socket helpers are outside this range, though `rg` shows callers earlier in the same file.
- Exact ABI layouts and many `VKI_*` request values come from headers outside this chunk.
- Unknown ioctl behavior is delegated to `ML_(PRE_unknown_ioctl)` and `ML_(POST_unknown_ioctl)`, whose implementations are outside this chunk.
