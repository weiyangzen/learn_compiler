## `sources/bpf-next/include/uapi/linux/ethtool_netlink.h`
- Purpose: hand-written UAPI additions for the ethtool generic-netlink family, layered on top of `ethtool_netlink_generated.h`; defines the public flag aggregate `ETHTOOL_FLAG_ALL` and non-generated enums for cable-test, TDR, and stats-group semantics.
- Important symbols: cable result codes (`ETHTOOL_A_CABLE_RESULT_CODE_*`), wire-pair IDs, info-source IDs, test notification status, nested TDR attribute enums, and stats group IDs plus per-group counter IDs for PHY/MAC/CTRL/RMON/PHY counters.
- Dependencies/integration/risk: includes `<linux/ethtool.h>` and the generated header; values are ABI-facing netlink attribute IDs so ordering is stability-critical. Study the split between generated request/attribute skeletons and these manually maintained semantic enums.

## `sources/bpf-next/include/uapi/linux/ethtool_netlink_generated.h`
- Purpose: auto-generated UAPI for the ethtool netlink protocol from `Documentation/netlink/specs/ethtool.yaml`; declares family name/version, message IDs, and the bulk of nested attribute enums.
- Important symbols: `ETHTOOL_GENL_NAME`, `ETHTOOL_GENL_VERSION`, header flags (`ETHTOOL_FLAG_*`), many `ETHTOOL_A_*` attribute namespaces, user/kernel message enums (`ETHTOOL_MSG_*`), and monitor multicast group name.
- Dependencies/integration/risk: consumed by userspace netlink clients and kernel handlers; attribute numbering and message IDs are ABI. Being generated means manual edits are wrong by design; regeneration path is explicitly documented.

## `sources/bpf-next/include/uapi/linux/eventfd.h`
- Purpose: minimal UAPI for `eventfd(2)` creation flags.
- Important symbols: `EFD_SEMAPHORE`, `EFD_CLOEXEC`, `EFD_NONBLOCK`; the latter two alias `O_CLOEXEC` and `O_NONBLOCK` from `<linux/fcntl.h>`.
- Dependencies/integration/risk: tiny wrapper around fcntl flags, so ABI compatibility depends on those aliases staying consistent. Study note: this header exposes flags only, not any eventfd struct ABI.

## `sources/bpf-next/include/uapi/linux/eventpoll.h`
- Purpose: UAPI for `epoll`, including control opcodes, event masks, event struct layout, and busy-poll ioctl parameters.
- Important symbols: `EPOLL_CTL_*`, `EPOLLIN`..`EPOLLET`, special flags like `EPOLLEXCLUSIVE`/`EPOLLWAKEUP`, `struct epoll_event`, `struct epoll_params`, and ioctls `EPIOCSPARAMS`/`EPIOCGPARAMS`.
- Dependencies/integration/risk: includes `<linux/fcntl.h>` and `<linux/types.h>`; `struct epoll_event` is packed on `__x86_64__` to preserve 32-bit compatibility, so layout is ABI-sensitive. Internal-looking `EPOLL_URING_WAKE` is still UAPI-visible.

## `sources/bpf-next/include/uapi/linux/exfat.h`
- Purpose: exFAT-specific ioctl surface, currently just shutdown control.
- Important symbols: `EXFAT_IOC_SHUTDOWN` and shutdown mode flags `EXFAT_GOING_DOWN_DEFAULT`, `FULLSYNC`, `NOSYNC`.
- Dependencies/integration/risk: depends on `<linux/types.h>` and `<linux/ioctl.h>`; ioctl number matches the common `'X',125` shutdown slot used by several filesystems. Risk is semantic drift across fs-specific shutdown flag meanings.

## `sources/bpf-next/include/uapi/linux/ext4.h`
- Purpose: ext4-specific ioctl ABI plus ext4-owned structs used by online resize, move extents, fs UUID, superblock tuning, and shutdown/state queries.
- Important symbols: large ioctl set (`EXT4_IOC_*`, `EXT4_IOC32_*`), `struct fsuuid`, `move_extent`, `ext4_new_group_input`, `ext4_tune_sb_params`, tune flag bits, state flags, checkpoint flags, and shutdown flags.
- Dependencies/integration/risk: pulls in generic FS/ioctl/fiemap types from `<linux/fs.h>`, `<linux/fiemap.h>`, etc.; many structs are variable-size or architecture-sensitive, especially the 32-bit compat ioctls. Study note: ext4 reuses generic shutdown numbering but defines ext4-specific flag names.

## `sources/bpf-next/include/uapi/linux/f2fs.h`
- Purpose: F2FS ioctl ABI for atomic/volatile writes, GC, defrag/move/flush, compression controls, resize, trim, and shutdown.
- Important symbols: `F2FS_IOC_*` family, shutdown flags, trim flags, `F2FS_IOPRIO_WRITE`, and the data structs `f2fs_gc_range`, `f2fs_defragment`, `f2fs_move_range`, `f2fs_flush_device`, `f2fs_sectrim_range`, `f2fs_comp_option`.
- Dependencies/integration/risk: small, struct-based ioctl contract over `<linux/types.h>` and `<linux/ioctl.h>`. Risk areas are ioctl semantic coupling to compression and atomic-write behavior not documented here, so this header alone is necessary but not sufficient for correct tooling.

## `sources/bpf-next/include/uapi/linux/fadvise.h`
- Purpose: exports POSIX file access advice constants for `posix_fadvise`.
- Important symbols: `POSIX_FADV_*`, with architecture-specific renumbering of `DONTNEED` and `NOREUSE` on `__s390x__`.
- Dependencies/integration/risk: no external includes; this is pure numeric ABI. The s390x exception is the key study note because code must not assume the usual Linux values on all architectures.

## `sources/bpf-next/include/uapi/linux/falloc.h`
- Purpose: flag definitions for `fallocate(2)` modes.
- Important symbols: `FALLOC_FL_KEEP_SIZE`, `PUNCH_HOLE`, `COLLAPSE_RANGE`, `ZERO_RANGE`, `INSERT_RANGE`, `UNSHARE_RANGE`, `WRITE_ZEROES`, plus `ALLOCATE_RANGE` and reserved `NO_HIDE_STALE`.
- Dependencies/integration/risk: documentation is embedded in comments; semantics and legal flag combinations are part of the ABI contract. Risk is misunderstanding mutually exclusive modes, especially `UNSHARE_RANGE` and `WRITE_ZEROES`.

## `sources/bpf-next/include/uapi/linux/fanotify.h`
- Purpose: full fanotify UAPI: event masks, init/mark flags, metadata/info record layouts, permission responses, and metadata buffer traversal helpers.
- Important symbols: event bits (`FAN_ACCESS`..`FAN_RENAME`), init/report flags (`FAN_REPORT_*`), mark flags/types, metadata/info structs (`fanotify_event_metadata`, `fanotify_event_info_*`), response structs, and helper macros like `FAN_EVENT_OK`/`FAN_EVENT_NEXT`.
- Dependencies/integration/risk: depends only on `<linux/types.h>` but defines a complex variable-length ABI. Several flags are explicitly deprecated/reserved; userspace must parse `info_type` records defensively and respect `FANOTIFY_METADATA_VERSION`.

## `sources/bpf-next/include/uapi/linux/fb.h`
- Purpose: classic framebuffer UAPI for ioctls, screen mode description, colormap/image/cursor structs, blanking, sync/vmode constants, and hardware capability identifiers.
- Important symbols: `FBIO*` ioctls, `fb_fix_screeninfo`, `fb_var_screeninfo`, `fb_bitfield`, `fb_cmap`, `fb_vblank`, `fb_image`, `fb_cursor`, many `FB_TYPE_*`, `FB_VISUAL_*`, `FB_ACCEL_*`, and activation/sync/vmode constants.
- Dependencies/integration/risk: includes `<linux/types.h>`, `<linux/i2c.h>`, `<linux/vesa.h>`; struct layout mixes fixed-width types with native `unsigned long`, so cross-arch ABI handling matters. The header is expansive and legacy-heavy; many accelerator IDs are historical.

## `sources/bpf-next/include/uapi/linux/fcntl.h`
- Purpose: Linux-specific `fcntl` commands, file seals, rw-hint enums, delegation struct, directory-notify bits, special fd constants, and `AT_*` flag namespace.
- Important symbols: `F_SETLEASE`..`F_SETDELEG`, `F_ADD_SEALS`/`F_GET_SEALS` with `F_SEAL_*`, `RWH_WRITE_LIFE_*`, `struct delegation`, `DN_*`, `AT_FDCWD`, pidfd/nsfs special negative fds, generic and per-syscall `AT_*` flags.
- Dependencies/integration/risk: extends arch `asm/fcntl.h` and shares flag values across different syscalls on purpose. Study note: several `AT_*` constants intentionally overlap, so misuse across syscalls is undefined behavior rather than type-safe.

## `sources/bpf-next/include/uapi/linux/fd.h`
- Purpose: full floppy-device ioctl ABI: geometry, formatting, drive parameters/state, FDC state, async write-error tracking, and raw-command submission.
- Important symbols: many structs (`floppy_struct`, `floppy_drive_params`, `floppy_drive_struct`, `floppy_fdc_state`, `floppy_raw_cmd`, etc.) and ioctls like `FDSETPRM`, `FDGETDRVPRM`, `FDRESET`, `FDRAWCMD`, `FDEJECT`.
- Dependencies/integration/risk: depends on `<linux/ioctl.h>` and `<linux/compiler.h>`; this is deeply legacy hardware ABI with pointer fields (`__user *`, kernel-private members visible in UAPI) and bit-packed semantics. Study note: raw command batching and many magic flags make this a sharp interface for tooling.

## `sources/bpf-next/include/uapi/linux/fdreg.h`
- Purpose: low-level floppy controller register offsets, status bits, command opcodes, DMA command IDs, and FDC version codes.
- Important symbols: register numbers (`FD_DOR`, `FD_STATUS`, `FD_DATA`), status masks (`STATUS_*`, `ST0_*`..`ST3_*`), command opcodes (`FD_READ`, `FD_WRITE`, `FD_CONFIGURE`, etc.), and controller version IDs (`FDC_82077`, `FDC_82078`, ...).
- Dependencies/integration/risk: pure constants header with no includes; mostly relevant to low-level floppy tooling or code that uses `FDRAWCMD`. Risk is hardware/legacy specificity and opaque magic-number semantics.

## `sources/bpf-next/include/uapi/linux/fib_rules.h`
- Purpose: routing policy rule UAPI used with rtnetlink for FIB/rule management.
- Important symbols: `struct fib_rule_hdr`, UID/port range structs, rule flags (`FIB_RULE_*`), rule attribute enum `FRA_*`, and rule actions `FR_ACT_*`.
- Dependencies/integration/risk: includes `<linux/rtnetlink.h>` and `<linux/types.h>`; attribute IDs and action values are rtnetlink ABI. Study note: several attributes extend classic policy routing with UID, L4 ports, DSCP, and flowlabel matching.

## `sources/bpf-next/include/uapi/linux/fiemap.h`
- Purpose: generic file extent mapping ioctl ABI (`FS_IOC_FIEMAP`).
- Important symbols: `struct fiemap_extent`, `struct fiemap`, request flags `FIEMAP_FLAG_*`, compatibility mask `FIEMAP_FLAGS_COMPAT`, and extent flags `FIEMAP_EXTENT_*`.
- Dependencies/integration/risk: flexible-array output ABI over `<linux/types.h>`; consumers must size buffers and interpret partial/extensible results correctly. Extent flags encode storage semantics like delayed allocation, inline data, unwritten, and shared extents.

## `sources/bpf-next/include/uapi/linux/filter.h`
- Purpose: classic socket filter / cBPF UAPI.
- Important symbols: `struct sock_filter`, `struct sock_fprog`, helper initializer macros `BPF_STMT`/`BPF_JUMP`, `BPF_MEMWORDS`, and ancillary-data offsets `SKF_AD_*`, `SKF_NET_OFF`, `SKF_LL_OFF`.
- Dependencies/integration/risk: includes `<linux/bpf_common.h>` and types/compiler headers; this is ABI for `SO_ATTACH_FILTER`-style filters, not modern eBPF program loading. Negative-offset ancillary access is a notable compatibility convention.

## `sources/bpf-next/include/uapi/linux/firewire-cdev.h`
- Purpose: very large char-device UAPI for FireWire userspace stacks: events, request/response structs, isochronous I/O, PHY packets, bus reset handling, resource management, and ioctl ABI history.
- Important symbols: event type constants, `fw_cdev_event_*` structs and `union fw_cdev_event`, many `FW_CDEV_IOC_*` ioctls, ABI version history, and command structs such as `fw_cdev_send_request`, `allocate`, `create_iso_context`, `queue_iso`, `allocate_iso_resource`, `send_phy_packet`.
- Dependencies/integration/risk: depends on `<linux/firewire-constants.h>` plus ioctl/types; many events are variable-length and ABI-version dependent, with newer timestamped variants added in kernel 6.5. Study note: the embedded changelog is essential because backward compatibility is negotiated via `fw_cdev_get_info.version`.

## `sources/bpf-next/include/uapi/linux/firewire-constants.h`
- Purpose: shared IEEE 1394 transaction, response, speed, ack, and retry constants.
- Important symbols: `TCODE_*`, `EXTCODE_*`, Linux-specific lock tcodes, `RCODE_*` and Linux-specific error rcodes, `SCODE_*`, `ACK_*`, and `RETRY_*`.
- Dependencies/integration/risk: standalone constants header used by the FireWire cdev ABI and likely kernel/userspace protocol code. The Linux-specific tcode/rcode extensions are important because they go beyond raw IEEE values.

## `sources/bpf-next/include/uapi/linux/fou.h`
- Purpose: auto-generated generic-netlink UAPI for Foo-over-UDP (FOU/GUE) management.
- Important symbols: `FOU_GENL_NAME`, `FOU_GENL_VERSION`, encapsulation type enum (`FOU_ENCAP_*`), attribute enum (`FOU_ATTR_*`), and command enum (`FOU_CMD_*`).
- Dependencies/integration/risk: generated from YAML, so numbering is protocol ABI and should not be hand-edited. Small header, but attribute coverage includes local/peer IPv4/IPv6, ports, protocol, and interface binding.

## `sources/bpf-next/include/uapi/linux/fpga-dfl.h`
- Purpose: UAPI for DFL-based FPGA device management, split across common, AFU/port, and FME ioctls.
- Important symbols: API/version constants, ioctl ranges (`DFL_FPGA_BASE`, `DFL_PORT_BASE`, `DFL_FME_BASE`), info/region/DMA/IRQ structs, and ioctls such as `DFL_FPGA_PORT_RESET`, `PORT_GET_INFO`, `PORT_DMA_MAP`, `FME_PORT_PR`.
- Dependencies/integration/risk: ioctl structs follow an extensible `argsz`/`flags` pattern similar to VFIO, which is the key ABI design choice. Risk areas are eventfd-based IRQ arrays and page-aligned DMA mapping assumptions.

## `sources/bpf-next/include/uapi/linux/fs.h`
- Purpose: core filesystem UAPI umbrella: generic ioctls, inode/xattr flags, clone/dedupe/trim structs, block-device ioctls, rw flags, pagemap and `/proc/<pid>/maps` query ABIs, and generic shutdown flags.
- Important symbols: `FS_IOC_*`, `BLK*` ioctls, `struct file_clone_range`, `fstrim_range`, `fsxattr`, `file_attr`, `logical_block_metadata_cap`, `file_dedupe_range*`, inode flag bits `FS_*_FL`, `RWF_*`, `pm_scan_arg`, `procmap_query`, and `FS_IOC_SHUTDOWN`.
- Dependencies/integration/risk: central include that pulls in limits, mount, fscrypt, fiemap, and types; it mixes stable generic ABI with newer procfs and logical-block-metadata interfaces. Study note: many filesystem-specific headers build directly on these generic constants and structs.

## `sources/bpf-next/include/uapi/linux/fscrypt.h`
- Purpose: fscrypt userspace API for encryption policies, key specification/add/remove/status ioctls, and legacy compatibility names.
- Important symbols: policy flags and modes, `fscrypt_policy_v1`/`v2`, `fscrypt_key_specifier`, provisioning/add/remove/status structs, and ioctls `FS_IOC_SET_ENCRYPTION_POLICY` through `FS_IOC_GET_ENCRYPTION_NONCE`.
- Dependencies/integration/risk: struct ABI uses tagged unions and variable-size payloads; v1 and v2 policies are intentionally different key-identification schemes. Risk is legacy/deprecated terminology and ioctl direction macros that look counterintuitive unless matched to existing ABI.

## `sources/bpf-next/include/uapi/linux/fsi.h`
- Purpose: UAPI for IBM FSI SCOM raw access and SBEFIFO timeout control.
- Important symbols: `struct scom_access`, interface error bits `SCOM_INTF_ERR_*`, PIB status codes `SCOM_PIB_*`, check/reset flags, and ioctls `FSI_SCOM_CHECK/READ/WRITE/RESET` plus SBEFIFO timeout setters.
- Dependencies/integration/risk: simple ioctl header over `<linux/types.h>` and `<linux/ioctl.h>`; intended for low-level tools needing raw hardware status instead of Linux error translation. Study note: comments explicitly say unknown future `intf_errors` bits must be treated as errors.

## `sources/bpf-next/include/uapi/linux/fsl_hypervisor.h`
- Purpose: ioctl ABI for Freescale/NXP hypervisor partition management, memory copy, doorbells, and remote DT property access.
- Important symbols: control structs (`fsl_hv_ioctl_restart/status/start/stop/memcpy/doorbell/prop`) and ioctls `FSL_HV_IOCTL_PARTITION_*`, `MEMCPY`, `DOORBELL`, `GETPROP`, `SETPROP`.
- Dependencies/integration/risk: uses `<linux/types.h>` only; all structs include a `ret` field carrying hypervisor error codes in-band. Risk is that semantics like partition `-1` meaning “self” are ABI conventions not encoded by types.

## `sources/bpf-next/include/uapi/linux/fsl_mc.h`
- Purpose: very small Management Complex command passthrough ABI for NXP MC devices.
- Important symbols: `MC_CMD_NUM_OF_PARAMS`, `struct fsl_mc_command` with little-endian header/params, and `FSL_MC_SEND_MC_COMMAND` ioctl.
- Dependencies/integration/risk: little-endian field types (`__le64`) matter; callers must serialize protocol words correctly regardless of host endianness. This is effectively a raw command mailbox ABI.

## `sources/bpf-next/include/uapi/linux/fsmap.h`
- Purpose: generic reverse-mapping / physical-space query ABI for `FS_IOC_GETFSMAP`.
- Important symbols: `struct fsmap`, `struct fsmap_head`, helpers `fsmap_sizeof()` and `fsmap_advance()`, header/output flags `FMH_*`, record flags `FMR_OF_*`, special-owner macros/constants, and the ioctl itself.
- Dependencies/integration/risk: flexible-array ioctl ABI over `<linux/types.h>`; callers must seed low/high keys and iterate using returned records. The inline helpers in a UAPI header are notable because they codify intended iteration behavior.

## `sources/bpf-next/include/uapi/linux/fsverity.h`
- Purpose: fs-verity userspace API for enabling verity, measuring digests, and reading verity metadata.
- Important symbols: hash algorithm IDs, `fsverity_enable_arg`, `fsverity_digest`, `fsverity_descriptor`, `fsverity_formatted_digest`, metadata type IDs, `fsverity_read_metadata_arg`, and `FS_IOC_ENABLE_VERITY`/`MEASURE_VERITY`/`READ_VERITY_METADATA`.
- Dependencies/integration/risk: variable-length structs and reserved fields are ABI-critical. Study note: comments distinguish between enable-time API and descriptor/digest formats needed by signing or external verification tools.

## `sources/bpf-next/include/uapi/linux/fuse.h`
- Purpose: the main FUSE protocol header, defining protocol version 7.45, message opcodes, init flags, request/reply structs, notifications, ioctls, directory entry encoding, security-context extensions, io-uring support, and long changelog history.
- Important symbols: `FUSE_KERNEL_VERSION/MINOR_VERSION`, `enum fuse_opcode`, `enum fuse_notify_code`, core structs (`fuse_in_header`, `fuse_out_header`, `fuse_attr`, `fuse_init_in/out`, `fuse_open_*`, `fuse_read/write_*`, `fuse_statx_*`, `fuse_dirent*`, many notify structs), feature flags (`FUSE_*`, `FOPEN_*`, `FATTR_*`), and FUSE device ioctls.
- Dependencies/integration/risk: dual-use by kernel and userspace, with careful 64-bit padding and feature negotiation. This header is heavily ABI-sensitive; study the changelog and init-flag negotiation first, because many later structs/flags are only valid after negotiated capability support.

## `sources/bpf-next/include/uapi/linux/futex.h`
- Purpose: futex and futex2 UAPI constants, vector-wait struct, robust-list ABI, waiter/owner bits, and encoded wake-op macros.
- Important symbols: classic ops `FUTEX_WAIT`..`FUTEX_LOCK_PI2`, private/realtime flags, futex2 flags (`FUTEX2_SIZE_*`, `NUMA`, `PRIVATE`), `struct futex_waitv`, `robust_list`, `robust_list_head`, owner/waiter bits, `FUTEX_BITSET_MATCH_ANY`, and `FUTEX_OP(...)`.
- Dependencies/integration/risk: core synchronization ABI over `<linux/compiler.h>` and `<linux/types.h>`; robust-list layout is explicitly frozen and coordinated with glibc. Risk is semantic complexity: some flag fields are bitfields-in-disguise rather than independent booleans.

## `sources/bpf-next/include/uapi/linux/gameport.h`
- Purpose: minimal gameport UAPI constants for mode selection and vendor IDs.
- Important symbols: `GAMEPORT_MODE_*` and `GAMEPORT_ID_VENDOR_*`.
- Dependencies/integration/risk: no includes, no structs, no ioctls; this is a pure constant namespace. Study note: it is much narrower than modern input APIs and looks mostly legacy-identification oriented.
