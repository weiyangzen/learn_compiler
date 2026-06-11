## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/drm/i915_drm.h`
- Purpose: large Intel i915 DRM userspace ABI header defining ioctl numbers, structs, enums, flags, perf/query interfaces, GEM buffer APIs, context/engine configuration, memory-region extensions, and protected-content/perf/query UAPIs.
- Important symbols/configuration: `struct i915_user_extension` is the extensibility backbone; `enum drm_i915_gem_engine_class`, `struct i915_engine_class_instance`, and `I915_CONTEXT_PARAM_ENGINES` define modern engine addressing; `DRM_I915_*`/`DRM_IOCTL_I915_*` enumerate legacy and current ioctls; GEM objects are modeled through `drm_i915_gem_create[_ext]`, `*_mmap*`, `*_execbuffer2`, `*_context_*`, `*_query*`, `*_perf_*`.
- Dependencies: includes `drm.h` and relies heavily on fixed-width kernel UAPI types, ioctl encoding macros, and `__user` pointers; many structs reference other UAPI-defined types not shown here, so ABI layout stability is critical.
- Integration role: this is the contract between userspace and the i915 kernel driver; perf, tracing, and any decoder/beautifier that wants stable symbolic names for ioctls, query IDs, engine classes, or perf event IDs depends on this header being accurate.
- Risks: the header mixes long-lived legacy ABI with newer extension-chain ABI, so consumers must honor MBZ/reserved fields, ioctl directionality, packed/flexible-array layouts, and subtle compatibility rules such as 32/64-bit pointer handling, deprecated aliases, and context/engine feature gating via `GETPARAM`/`QUERY`.
- Study notes: useful clusters are `GETPARAM` capability discovery, `QUERY` blobs for topology/engines/memory/perf, `EXECBUFFER2` submission plus fences/extensions, context creation/setparam flows, and `GEM_CREATE_EXT` memory-region/protected-content/PAT extensions; comments document many sequencing rules and failure modes directly.

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/fadvise.h`
- Purpose: defines the numeric `POSIX_FADV_*` advice constants for `posix_fadvise`-style interfaces.
- Important symbols/configuration: `POSIX_FADV_NORMAL`, `RANDOM`, `SEQUENTIAL`, `WILLNEED`, plus architecture-specific values for `DONTNEED` and `NOREUSE`.
- Dependencies: standalone except for preprocessor architecture check on `__s390x__`.
- Integration role: gives userspace and tracing code the canonical advice numbers needed to decode syscall arguments consistently across architectures.
- Risks: `POSIX_FADV_DONTNEED` and `POSIX_FADV_NOREUSE` are intentionally different on s390x, so hardcoding generic values in beautifiers or ABI tooling would misdecode traces there.
- Study notes: this is a small but architecture-sensitive header; the only real nuance is the s390x conditional.

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/fcntl.h`
- Purpose: Linux UAPI supplement to `fcntl`, `*at`, and related descriptor/path operation constants, including seals, rw-hints, delegations, directory notification flags, and special dirfd/fd namespace values.
- Important symbols/configuration: Linux-specific commands `F_SETLEASE` through `F_SET_FILE_RW_HINT`, sealing flags `F_SEAL_*`, write-life hints `RWH_WRITE_LIFE_*`, `struct delegation`, `DN_*` notify bits, `AT_*` generic and per-syscall flags, and special negative dirfd/fd values like `AT_FDCWD`, `PIDFD_SELF_THREAD`, `FD_INVALID`.
- Dependencies: includes `asm/fcntl.h`, `linux/openat2.h`, and `linux/types.h`; this layers Linux extensions on top of arch-specific `fcntl` basics.
- Integration role: provides constants needed by syscall decoders and userspace that interact with `fcntl`, `renameat2`, `unlinkat`, `name_to_handle_at`, `execveat2`, and pidfd-/namespace-root-related APIs.
- Risks: several `AT_*` values intentionally overlap across syscalls and are only meaningful in context; generic decoders must know the specific syscall to avoid false interpretations. Negative special-fd values are also ABI-significant and easy to mishandle.
- Study notes: separate the truly generic flags from syscall-specific undefined-behavior flags; the comments explicitly explain overlap policy and are part of the ABI usage contract.

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/fs.h`
- Purpose: broad filesystem UAPI header covering generic FS/block ioctls, inode/file attribute structs and flags, dedupe/clone/trim structs, read/write flags, pagemap and procmap ioctl ABIs, and miscellaneous filesystem constants.
- Important symbols/configuration: `struct fsxattr` and `struct file_attr` for inode attributes; `FS_XFLAG_*` and `FS_*_FL` flag sets; block-device ioctls `BLK*`; cloning/dedupe ioctls `FICLONE`, `FIDEDUPERANGE`; per-IO flags `RWF_*`; procfs query ioctls `PAGEMAP_SCAN`/`PROCMAP_QUERY` and their structs.
- Dependencies: includes `linux/limits.h`, `linux/ioctl.h`, `linux/types.h`, optionally `linux/fscrypt.h`, and `linux/mount.h` outside kernel builds.
- Integration role: central header for syscall/ioctl decoders and userspace tools touching generic file, block, procfs, and pagemap/query interfaces; in this repo subset it is a source of stable symbolic names for perf trace beautification.
- Risks: this file mixes old fixed-layout ioctls with newer size-versioned structs (`file_attr`, `pm_scan_arg`, `procmap_query`), so consumers must respect struct sizes, reserved-zero fields, flexible arrays, and context-specific semantics of flags. Some macros alias identical values for different subsystems.
- Study notes: useful conceptual buckets are block ioctls, inode attribute APIs, dedupe/clone APIs, `preadv2/pwritev2` flags, and the newer procfs query ABIs; the comments clearly identify which structs are versioned and extensible.

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/mount.h`
- Purpose: mount-related UAPI header spanning classic `MS_*` mount flags and newer mount API structures/flags for `open_tree`, `move_mount`, `fsopen/fsconfig/fsmount`, `mount_setattr`, `statmount`, and `listmount`.
- Important symbols/configuration: classic `MS_*` flags and `MS_RMT_MASK`; `OPEN_TREE_*`, `MOVE_MOUNT_*`, `FSOPEN_CLOEXEC`, `enum fsconfig_command`; `MOUNT_ATTR_*` with `struct mount_attr`; `struct statmount`, `struct mnt_id_req`, and `STATMOUNT_*` selection bits.
- Dependencies: includes `linux/types.h`; `OPEN_TREE_CLOEXEC` uses `O_CLOEXEC`, so inclusion order/context matters.
- Integration role: canonical definitions for mount syscalls and mount-info query syscalls; for perf trace beautifiers this supplies names for flags, commands, and layout of returned metadata structures.
- Risks: there are multiple generations of mount API in one file, and some flags are kernel-internal or only valid for specific syscalls. `statmount` is explicitly mask-/buffer-size-driven, so decoders and callers must honor selected-field semantics and string-offset conventions.
- Study notes: separate legacy `mount(2)` flags from the fd-based mount API; `statmount`/`listmount` are structured-query interfaces more like `statx` than older text-based mount inspection.

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/prctl.h`
- Purpose: exhaustive `prctl(2)` command and flag header covering process behavior, privilege/capability controls, architecture-specific execution state, speculation mitigations, memory policy, syscall dispatch, CFI/shadow stack, and other per-thread/process settings.
- Important symbols/configuration: `PR_SET_*`/`PR_GET_*` command numbers, `struct prctl_mm_map` for `PR_SET_MM_MAP`, and many feature-specific sub-flags such as `PR_SPEC_*`, `PR_MTE_*`, `PR_SCHED_CORE_*`, `PR_MDWE_*`, `PR_SHADOW_STACK_*`, `PR_CFI_*`.
- Dependencies: includes `linux/types.h`; uses `_BITUL` near the end, so consuming build context needs the macro available through prior headers.
- Integration role: key symbol table for syscall decoders and any userspace manipulating advanced process controls; the breadth of commands makes this a high-value beautifier header.
- Risks: commands are heterogeneous and architecture-conditional in practice even when always defined here. Many sub-APIs reuse bitfields with command-specific meaning, and some controls are write-once/lock-like or explicitly documented as restore/debug-only.
- Study notes: best read as clusters: core process identity/dumpability, capability/security controls, arch vector/tag/pointer-auth controls, scheduler/speculation controls, memory-management knobs, and new hardening controls like MDWE, shadow stack, and CFI.

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/sched.h`
- Purpose: defines clone/unshare flags, `clone3` argument ABI, scheduling policy IDs, and `sched_{set,get}attr` flag bits.
- Important symbols/configuration: `CLONE_*` low 32-bit flags plus `CLONE_CLEAR_SIGHAND`/`CLONE_INTO_CGROUP`; versioned `struct clone_args`; scheduling classes `SCHED_NORMAL` through `SCHED_EXT`; `SCHED_FLAG_*` capability bits and combined masks.
- Dependencies: includes `linux/types.h`; `struct clone_args` relies on `__aligned_u64` ABI types.
- Integration role: essential for decoding task creation and scheduler syscalls, especially modern `clone3` traces where field order, size versioning, and flag meanings matter.
- Risks: `clone` flags have mixed applicability across `clone`, `clone3`, and `unshare`, and `CSIGNAL` overlaps with low bits. The size-versioned `clone_args` ABI means consumers must key interpretation off supplied struct size.
- Study notes: pay attention to which flags are valid only for `clone3`, which are shared with `unshare`, and how `CLONE_ARGS_SIZE_VER*` encodes ABI growth.

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/stat.h`
- Purpose: provides file mode macros and the modern `statx` ABI, including timestamps, request/result masks, and file attribute bits.
- Important symbols/configuration: classic `S_IF*`, `S_IS*`, and permission bits when glibc does not provide them; `struct statx_timestamp`; `struct statx`; request bits `STATX_*`; returned attribute bits `STATX_ATTR_*`.
- Dependencies: includes `linux/types.h`; conditionally defines mode macros depending on kernel/glibc context.
- Integration role: used by syscall decoders and userspace for interpreting `statx` results and fallback mode constants; in perf beautification, it maps masks and attribute bits to symbolic names.
- Risks: `statx` is explicitly partial-result based, so callers and decoders must distinguish requested, supported, and returned fields. Some fields are newer extensions, and `STATX_ALL` is deprecated compatibility shorthand.
- Study notes: the core mental model is request mask vs returned `stx_mask`; comments clearly spell out when fabricated compatibility values may appear.

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/usbdevice_fs.h`
- Purpose: UAPI for the usbdevfs device filesystem, defining direct USB userspace ioctl structs, URB layout, capability flags, and ioctl numbers.
- Important symbols/configuration: transfer structs `usbdevfs_ctrltransfer`, `usbdevfs_bulktransfer`; async URB structs `usbdevfs_urb` and `usbdevfs_iso_packet_desc`; interface/driver/claim structs; capability bits `USBDEVFS_CAP_*`; ioctl namespace `USBDEVFS_*`.
- Dependencies: includes `linux/types.h` and `linux/magic.h`; several ioctl macros reference compat structs like `*_32` not defined in this excerpt, implying additional ABI definitions elsewhere.
- Integration role: enables userspace to submit control/bulk/iso requests, claim interfaces, manage streams, inspect topology, and negotiate capabilities; for perf trace code it supplies symbolic ioctl metadata.
- Risks: many structs carry raw userspace pointers and flexible-array payloads, so layout and compat handling are delicate. The presence of 32-bit compat ioctl variants means decoders must not assume native-pointer layouts. Async URB semantics are stateful and completion-signal based.
- Study notes: useful buckets are synchronous transfers, async URBs, interface/driver management, hub/topology info, and capability discovery; note the variable-length `USBDEVFS_CONNINFO_EX(len)` ioctl encoding.

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/vhost.h`
- Purpose: userspace ABI for controlling in-kernel vhost virtio accelerators, including feature negotiation, vring setup, worker management, backend binding, and device-family-specific ioctls for net/scsi/vsock/vdpa.
- Important symbols/configuration: base ioctls `VHOST_GET/SET_FEATURES`, owner lifecycle `VHOST_SET_OWNER`/`RESET_OWNER`, memory and logging setup, vring configuration ioctls, worker ioctls `VHOST_NEW_WORKER`/`FREE_WORKER`, backend feature ioctls, and the large `VHOST_VDPA_*` control surface.
- Dependencies: includes `linux/vhost_types.h`, `linux/types.h`, and `linux/ioctl.h`; most ioctl payload structs come from `vhost_types.h`, so this header is the command-number layer over shared ABI types.
- Integration role: this is the control-plane contract hypervisors use to drive vhost devices; in perf trace beautification it is the source of ioctl command names and high-level semantic grouping.
- Risks: ordering/state rules matter heavily here: ownership must be established first, some changes are invalid while active, and worker/vring/device state is cross-coupled. Because many ioctls reuse shared structs with index/num dual-use fields, decoding without command context is error-prone.
- Study notes: read in phases: device ownership and features, memory/logging, vring setup and eventfds, backend-specific extensions, then modern vdpa controls. The comments document lifecycle constraints that are effectively part of the ABI.
