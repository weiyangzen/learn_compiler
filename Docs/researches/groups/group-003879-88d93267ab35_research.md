## `sources/bpf-next/include/uapi/linux/pidfd.h`
- Purpose/integration: UAPI contract for pidfd operations: open flags, signal-routing flags, namespace/info ioctls, and the extensible `struct pidfd_info` returned by `PIDFD_GET_INFO`.
- Key symbols/deps: pulls in `linux/types.h`, `linux/fcntl.h`, `linux/ioctl.h`; aliases `PIDFD_NONBLOCK`/`PIDFD_THREAD` to existing open flags; defines namespace getter ioctls plus `_IOWR(..., struct pidfd_info)`; `PIDFD_INFO_SIZE_VER*` and `supported_mask` are explicit ABI versioning hooks.
- Risks/study notes: userspace must treat `pidfd_info.mask` like `statx` and verify returned bits before reading fields; comments warn data can be stale immediately after ioctl success; `PIDFD_STALE`/`PIDFD_AUTOKILL` exist only under `__KERNEL__`, so they are not userspace ABI.

## `sources/bpf-next/include/uapi/linux/pkt_cls.h`
- Purpose/integration: central traffic-control classifier/action UAPI for netlink attributes, action IDs, classifier-specific attribute enums, and fixed binary layouts used by `tc` userspace and kernel qdisc/classifier modules.
- Key symbols/deps: depends on `linux/types.h` and `linux/pkt_sched.h`; defines generic action attrs (`TCA_ACT_*`), action result codes (`TC_ACT_*`), classifier flags, and many classifier-specific enums/structs such as `tc_police`, `tc_u32_sel`, `tcf_ematch_hdr`, and the large `TCA_FLOWER_*` key space.
- Risks/study notes: this file is ABI-dense and append-only in practice; many enums represent netlink attribute numbers, so ordering matters; variable-length structs (`keys[]`, `kcnts[]`) and bitfield-like flags require exact packing/endianness discipline; comments mark old compatibility IDs and deprecated/reusable values that tools must not reinterpret casually.

## `sources/bpf-next/include/uapi/linux/pkt_sched.h`
- Purpose/integration: companion UAPI for traffic schedulers/qdiscs, exposing common handle math, rate/size descriptions, qdisc option structs, stats structs, and per-qdisc netlink attribute enums.
- Key symbols/deps: depends on `linux/const.h` and `linux/types.h`; defines handle macros (`TC_H_*`), `tc_stats`, `tc_ratespec`, and a large set of qdisc configs/stats such as `tc_tbf_qopt`, `tc_red_qopt`, `tc_netem_qopt`, `tc_mqprio_qopt`, `tc_codel_xstats`, `tc_fq_qd_stats`, `tc_etf_qopt`, and TAPRIO/CAKE/DUALPI2 attribute spaces.
- Risks/study notes: many structs embed timing/rate units in comments rather than types, so callers must honor units exactly; newer ioctls/netlink attributes often coexist with v1 layouts and valid-flag masks; ABI stability depends on preserving enum order, struct sizes, and reserved fields.

## `sources/bpf-next/include/uapi/linux/pktcdvd.h`
- Purpose/integration: ioctl-facing UAPI for the packet-writing layer for optical media devices, mainly device setup/teardown/status management.
- Key symbols/deps: depends on `linux/types.h`; defines media/device/status constants and `struct pkt_ctrl_command`, with `PACKET_CTRL_CMD` as `_IOWR('X', 1, struct pkt_ctrl_command)`.
- Risks/study notes: several macros are historical/internal-looking (`PACKET_DEBUG`, `PACKET_WAIT_TIME`, `HZ`) and not ordinary userspace knobs; the actual userspace ABI here is narrow and command-struct based.

## `sources/bpf-next/include/uapi/linux/pmu.h`
- Purpose/integration: PowerMac PMU command/ioctl definitions for `/dev/pmu`, covering power, RTC, battery, ADB, I2C, and sleep/backlight controls.
- Key symbols/deps: mostly command/bit constants (`PMU_*`), PMU model enums, wake/power-event enums, and ioctl definitions built on `linux/ioctl.h` such as `PMU_IOC_SLEEP`, `PMU_IOC_GET_BACKLIGHT`, `PMU_IOC_GET_MODEL`.
- Risks/study notes: comments show legacy semantics and architecture-specific scope; ioctl payload types use `size_t` in macros even when comments describe `u32*`, so 32/64-bit userspace compatibility deserves attention.

## `sources/bpf-next/include/uapi/linux/poll.h`
- Purpose/integration: thin UAPI forwarding header for poll-related constants and structs.
- Key symbols/deps: only includes `asm/poll.h`, meaning the effective ABI is architecture-provided.
- Risks/study notes: portability analysis has to continue into the arch header; this file itself contributes no independent constants or layouts.

## `sources/bpf-next/include/uapi/linux/posix_acl.h`
- Purpose/integration: compact constant-only UAPI for POSIX ACL tag, type, permission, and undefined-ID values.
- Key symbols/deps: defines `ACL_TYPE_ACCESS`, `ACL_USER_OBJ`, `ACL_GROUP`, `ACL_MASK`, `ACL_READ/WRITE/EXECUTE`, and `ACL_UNDEFINED_ID`.
- Risks/study notes: there are no structs here; on-disk/xattr binary layout lives separately in `posix_acl_xattr.h`, so this file is semantic labeling rather than serialization.

## `sources/bpf-next/include/uapi/linux/posix_acl_xattr.h`
- Purpose/integration: binary xattr encoding for POSIX ACLs as exposed to userspace.
- Key symbols/deps: depends on `linux/types.h`; defines `POSIX_ACL_XATTR_VERSION`, `struct posix_acl_xattr_header`, and little-endian `struct posix_acl_xattr_entry` fields `e_tag`, `e_perm`, `e_id`.
- Risks/study notes: endianness is explicit (`__le16`, `__le32`), so parsers must not assume host order; `ACL_UNDEFINED_ID` is repeated here because this header stands alone for the serialized format.

## `sources/bpf-next/include/uapi/linux/posix_types.h`
- Purpose/integration: baseline POSIX-visible kernel typedef glue, especially fd sets and a few common kernel scalar types.
- Key symbols/deps: includes `linux/stddef.h` and then arch-specific `asm/posix_types.h`; defines `__FD_SETSIZE` as 1024, `__kernel_fd_set`, `__kernel_sighandler_t`, `__kernel_key_t`, `__kernel_mqd_t`.
- Risks/study notes: actual type surface is completed by the arch header; fd-set size is frozen here for ABI compatibility, so any consumer relying on larger sets would be incompatible.

## `sources/bpf-next/include/uapi/linux/ppdev.h`
- Purpose/integration: ioctl API for the userspace parallel-port driver, covering data/control/status access, claiming/releasing, IEEE1284 negotiation, timing, and flags.
- Key symbols/deps: defines `PP_IOCTL` command family, `struct ppdev_frob_struct`, and many `_IO*` commands like `PPSETMODE`, `PPCLAIM`, `PPNEGOT`, `PPGETTIME`, `PPGETMODES`, `PPGETFLAGS`.
- Risks/study notes: this header assumes ioctl/time macros/types arrive from indirect includes; obsolete commands are preserved with `OBSOLETE__IOR/_IOW` names for ABI continuity; `struct timeval` use means time ABI compatibility matters.

## `sources/bpf-next/include/uapi/linux/ppp-comp.h`
- Purpose/integration: PPP Compression Control Protocol constants and compression-option encodings shared with PPP userspace.
- Key symbols/deps: defines CCP packet access macros, option sizes, BSD-Compress constants/macros, Deflate option encoding helpers, MPPE option IDs, and placeholder IDs for unsupported methods.
- Risks/study notes: this is protocol-encoding material, not syscall metadata; helpers operate on raw packet bytes, so callers must supply correctly sized buffers and network-order interpretation.

## `sources/bpf-next/include/uapi/linux/ppp-ioctl.h`
- Purpose/integration: ioctl and socket-filter-facing control API for PPP units/channels, flags, compression setup, NP modes, debug, idle stats, and L2TP stats.
- Key symbols/deps: depends on `linux/types.h`, `linux/compiler.h`, `linux/ppp_defs.h`; defines flag bitfield `SC_*`, `struct npioctl`, `struct ppp_option_data`, `struct pppol2tp_ioc_stats`, and many `PPPIOC*` command macros.
- Risks/study notes: this header mixes plain integers, pointers (`__user *ptr`), bitfields, socket filter structs, and multiple idle-time ABI variants (`ppp_idle`, `ppp_idle32`, `ppp_idle64`); userspace must choose the matching ioctl/data layout carefully.

## `sources/bpf-next/include/uapi/linux/ppp_defs.h`
- Purpose/integration: core PPP frame/protocol definitions plus statistics and idle-time structs shared with the PPP ioctl layer.
- Key symbols/deps: defines frame helpers (`PPP_ADDRESS`, `PPP_PROTOCOL`), protocol numbers (`PPP_IP`, `PPP_LCP`, etc.), `ext_accm`, `enum NPmode`, stats structs (`pppstat`, `vjstat`, `compstat`, `ppp_stats`, `ppp_comp_stats`), and idle structs.
- Risks/study notes: protocol constants include a deliberate alias (`PPP_CCP` and `PPP_MPLSCP` both `0x80fd`) visible in this subset; time structs explicitly expose 32-bit and 64-bit compatibility forms.

## `sources/bpf-next/include/uapi/linux/pps.h`
- Purpose/integration: userspace PPS timestamp API, including capability/mode bits, time structs, fetch/bind ioctls, and explicit compat layouts.
- Key symbols/deps: depends on `linux/types.h` and `linux/ioctl.h`; defines `struct pps_ktime`, `pps_kinfo`, `pps_kparams`, compat-packed variants, mode flags (`PPS_CAPTUREASSERT`, `PPS_OFFSETCLEAR`, `PPS_TSFMT_TSPEC`), and ioctls like `PPS_GETPARAMS`, `PPS_FETCH`.
- Risks/study notes: the comments document alignment problems across 32/64-bit ABIs and explain why compat structs are packed/aligned(4); timestamp format and mode bits are central to correct interpretation.

## `sources/bpf-next/include/uapi/linux/pps_gen.h`
- Purpose/integration: small ioctl API for PPS generator devices, separate from timestamp-capture PPS.
- Key symbols/deps: depends on `linux/types.h` and `linux/ioctl.h`; defines `struct pps_gen_event`, `PPS_GEN_EVENT_MISSEDPULSE`, and ioctls `PPS_GEN_SETENABLE`, `PPS_GEN_USESYSTEMCLOCK`, `PPS_GEN_FETCHEVENT`.
- Risks/study notes: minimal ABI with only one documented event type in this snapshot; consumers should be ready for additional event constants later.

## `sources/bpf-next/include/uapi/linux/pr.h`
- Purpose/integration: persistent reservation ioctl ABI, mainly for block/storage devices with SCSI-shaped status codes.
- Key symbols/deps: depends on `linux/types.h`; defines `enum pr_status`, `enum pr_type`, request structs (`pr_registration`, `pr_reservation`, `pr_preempt`, `pr_clear`, `pr_read_keys`, `pr_read_reservation`), flag `PR_FL_IGNORE_KEY`, and `IOC_PR_*` ioctls.
- Risks/study notes: pointer passing for read-keys is via integer field `keys_ptr`, so userspace must handle 32/64-bit pointer marshalling correctly; comments note the error model is inherited from SCSI.

## `sources/bpf-next/include/uapi/linux/prctl.h`
- Purpose/integration: massive prctl operation-number registry and related payload struct definitions used directly by the `prctl(2)` syscall.
- Key symbols/deps: depends on `linux/types.h`; defines operation IDs from classic process naming/dumpability to recent controls for speculation, tagged addresses, SUD, arm64 SVE/SME, RISC-V vector state, shadow stacks, futex hash, and CFI; the main payload struct here is `struct prctl_mm_map`.
- Risks/study notes: this file is append-heavy and ABI-stable by numeric opcode; many operations overload argument positions with op-specific bitmasks, so correctness depends on pairing the right constants and argument shapes; architecture-specific sections coexist in the same namespace.

## `sources/bpf-next/include/uapi/linux/psample.h`
- Purpose/integration: generic-netlink UAPI for packet sampling metadata and sample-group management.
- Key symbols/deps: defines attribute enums (`PSAMPLE_ATTR_*`), command enums (`PSAMPLE_CMD_*`), nested tunnel key attribute enums, and generic-netlink family names/version strings.
- Risks/study notes: there are no structs here; layout is netlink attribute driven, so enum numbering and documented value types in comments are the ABI; `PSAMPLE_ATTR_SAMPLE_RATE` semantics change when `PSAMPLE_ATTR_SAMPLE_PROBABILITY` is present.

## `sources/bpf-next/include/uapi/linux/psci.h`
- Purpose/integration: shared ARM/ARM64/KVM/userspace constants for PSCI firmware call numbers, return codes, and power-state/version encoding helpers.
- Key symbols/deps: mostly macro math: `PSCI_0_2_FN*`, `PSCI_1_*` function IDs, power-state masks/shifts, version decode/build helpers, and `PSCI_RET_*` status codes.
- Risks/study notes: this is protocol/firmware ABI rather than Linux syscall ABI; 32-bit and 64-bit call IDs are distinct and must not be mixed.

## `sources/bpf-next/include/uapi/linux/psp-dbc.h`
- Purpose/integration: ioctl ABI for AMD Dynamic Boost Control commands mediated by the PSP.
- Key symbols/deps: depends on `linux/types.h`; defines fixed-size packed request structs (`dbc_user_nonce`, `dbc_user_setuid`, `dbc_user_param`), ioctl family `DBCIOCNONCE`/`DBCIOCUID`/`DBCIOCPARAM`, and `enum dbc_cmd_msg` parameter IDs.
- Risks/study notes: all visible structs are `__packed`, so user/kernel code must not assume natural alignment; comments define a stateful authenticated workflow where nonce, UID registration, and signed parameter access must occur in sequence.

## `sources/bpf-next/include/uapi/linux/psp-sev.h`
- Purpose/integration: platform-management ioctl ABI for AMD SEV/SNP firmware commands.
- Key symbols/deps: depends on `linux/types.h`; defines command enum, extensive `sev_ret_code` firmware statuses, many packed parameter structs for status/cert export/ID/SNP config/VLEK load, and the generic envelope `struct sev_issue_cmd` used with `SEV_ISSUE_CMD`.
- Risks/study notes: the interface is intentionally generic, with `cmd` selecting the payload layout behind `data`; many fields are userspace pointers encoded as integers (`address`), so exact struct packing and 64-bit pointer handling are essential; deprecated `SEV_GET_ID` is still present.

## `sources/bpf-next/include/uapi/linux/psp-sfs.h`
- Purpose/integration: ioctl ABI for AMD Seamless Firmware Servicing package update/version queries through the PSP.
- Key symbols/deps: depends on `linux/types.h`; defines packed structs `sfs_user_get_fw_versions` and `sfs_user_update_package`, fixed buffer sizes, and `SFSIOCFWVERS` / `SFSIOCUPDATEPKG`.
- Risks/study notes: the API is narrow but opaque, with `blob` carrying firmware-defined content and status/error reporting split into standard errno plus `sfs_status`/`sfs_extended_status`.

## `sources/bpf-next/include/uapi/linux/psp.h`
- Purpose/integration: auto-generated generic-netlink UAPI for a `psp` networking family, not related to AMD PSP despite the name overlap.
- Key symbols/deps: generated from `Documentation/netlink/specs/psp.yaml`; defines family name/version, version enum, device/association/key/stats attribute enums, command enums, and multicast group names.
- Risks/study notes: as YNL-generated UAPI, enum numbering is the contract; there are no structs here, so serialization is entirely netlink-attribute based.

## `sources/bpf-next/include/uapi/linux/ptp_clock.h`
- Purpose/integration: userspace ioctl ABI for IEEE 1588 PTP hardware clocks: capabilities, external timestamps, periodic outputs, cross-timestamping, pin muxing, and event reporting.
- Key symbols/deps: depends on `linux/ioctl.h` and `linux/types.h`; defines flag sets and valid-flag masks, time/caps structs, request structs (`ptp_extts_request`, `ptp_perout_request`), offset-measurement structs, `ptp_pin_desc`, event struct, and both legacy and v2 ioctl numbers.
- Risks/study notes: several APIs preserve old struct layouts while adding stricter flag validation in `*_REQUEST2`; comments document backward-compatible reuse of reserved space in `ptp_sys_offset_extended`; unit correctness and union interpretation matter.

## `sources/bpf-next/include/uapi/linux/ptrace.h`
- Purpose/integration: ptrace request-number registry plus shared structs for siginfo peeking, seccomp metadata, syscall-stop reporting, rseq config, and syscall user dispatch configuration.
- Key symbols/deps: depends on `linux/types.h` and ends with `asm/ptrace.h`; defines classic `PTRACE_*` requests, option bits/events, `struct ptrace_peeksiginfo_args`, `seccomp_metadata`, `ptrace_syscall_info`, `ptrace_rseq_configuration`, `ptrace_sud_config`.
- Risks/study notes: some semantics depend on arch regsets and `NT_*` note types not defined here; the syscall-info union is op-dependent and partially sparse, so tools must branch on `op` before reading members.

## `sources/bpf-next/include/uapi/linux/pwm.h`
- Purpose/integration: character-device ioctl ABI for exclusive reservation and waveform programming of PWM channels.
- Key symbols/deps: depends on `linux/ioctl.h` and `linux/types.h`; defines `struct pwmchip_waveform` with period/duty/offset in ns, plus request/free/get/round/set ioctls.
- Risks/study notes: comments explicitly distinguish rounded versus exact programming semantics; a `period_length_ns` of zero means disabled, and exact-set may fail with `-EDOM` if hardware cannot realize the waveform.

## `sources/bpf-next/include/uapi/linux/qemu_fw_cfg.h`
- Purpose/integration: ABI for QEMU `fw_cfg` firmware configuration interface, including selector IDs, file-directory entry layout, DMA access format, and vmcoreinfo metadata.
- Key symbols/deps: depends on `linux/types.h`; defines selector constants (`FW_CFG_*`), `struct fw_cfg_file`, DMA control bits and `struct fw_cfg_dma_access`, plus `struct fw_cfg_vmcoreinfo`.
- Risks/study notes: serialized fields use mixed endianness (`__be*` for fw_cfg transport, `__le*` for vmcoreinfo helper struct); selector namespace includes write and arch-local flag bits that must be masked properly.

## `sources/bpf-next/include/uapi/linux/qnx4_fs.h`
- Purpose/integration: on-disk QNX4 filesystem layout definitions shared with userspace tools.
- Key symbols/deps: depends on `linux/types.h`, `linux/qnxtypes.h`, `linux/magic.h`; defines block/entry sizing constants, file/status flags, and disk-layout structs `qnx4_inode_entry`, `qnx4_link_info`, `qnx4_xblk`, `qnx4_super_block`.
- Risks/study notes: fields are little-endian or QNX typedef wrappers, so parsers must not treat them as native host structs blindly; fixed-name-size and extent-count constants shape disk parsing.

## `sources/bpf-next/include/uapi/linux/qnxtypes.h`
- Purpose/integration: foundational QNX4 on-disk scalar/extent typedefs used by `qnx4_fs.h`.
- Key symbols/deps: depends on `linux/types.h`; defines `qnx4_nxtnt_t`, `qnx4_ftype_t`, `qnx4_xtnt_t`, and qnx4-specific mode/uid/gid/off/nlink typedefs.
- Risks/study notes: all types are explicit little-endian or byte-sized aliases, reinforcing that QNX4 parsing must handle endianness manually.

## `sources/bpf-next/include/uapi/linux/qrtr.h`
- Purpose/integration: socket-address and control-packet UAPI for QRTR messaging.
- Key symbols/deps: depends on `linux/socket.h` and `linux/types.h`; defines broadcast/control port constants, `struct sockaddr_qrtr`, packet type enum, and packed `struct qrtr_ctrl_pkt`.
- Risks/study notes: control-packet union members are little-endian fields; userspace must discriminate packet format via command/type rather than raw union access.

## `sources/bpf-next/include/uapi/linux/quota.h`
- Purpose/integration: quota-control syscall/netlink ABI: quotactl commands, format IDs, quota info structs, validity flags, and warning netlink enums.
- Key symbols/deps: depends on `linux/types.h`; defines `QCMD`, `Q_*` commands, quota format IDs, `if_dqblk`, `if_nextdqblk`, `if_dqinfo`, flag bitmaps (`QIF_*`, `IIF_*`, `DQF_*`), and quota netlink command/attribute enums.
- Risks/study notes: user/kernel exchange mixes traditional quotactl numbers and newer netlink notifications; `QCMD` packing and per-field-validity masks are key to correct callers.

## `sources/bpf-next/include/uapi/linux/radeonfb.h`
- Purpose/integration: tiny framebuffer ioctl header for Radeon mirror-state control.
- Key symbols/deps: depends on `asm/ioctl.h` and `linux/types.h`; exposes display flags `ATY_RADEON_LCD_ON` / `ATY_RADEON_CRT_ON` and ioctls `FBIO_RADEON_GET_MIRROR` / `SET_MIRROR`.
- Risks/study notes: uses `size_t` as ioctl payload type, so 32/64-bit ABI details matter; otherwise the surface is minimal.

## `sources/bpf-next/include/uapi/linux/raid/md_p.h`
- Purpose/integration: physical/on-disk Linux MD RAID metadata definitions, including legacy superblock, v1 superblock, disk descriptors, and RAID5 journal/PPL log formats.
- Key symbols/deps: depends on `linux/types.h` and `asm/byteorder.h`; defines superblock sizing/offset macros, disk-state/role bits, `mdp_disk_t`, `mdp_super_t`, helper `md_event()`, v1 `struct mdp_superblock_1`, feature bits, and packed log metadata structs for r5l and PPL.
- Risks/study notes: this is ABI-critical storage metadata with explicit endianness branches and packed layouts; even small field-order changes would break array assembly; comments document subtle reshape/recovery semantics encoded in fields like `delta_disks`, `reshape_position`, and feature bits.

## `sources/bpf-next/include/uapi/linux/raid/md_u.h`
- Purpose/integration: userspace ioctl API for configuring and querying MD RAID arrays.
- Key symbols/deps: defines version constants, ioctl numbers for status/configuration/run/stop operations, and user-visible structs `mdu_version_t`, `mdu_array_info_t`, `mdu_disk_info_t`, `mdu_start_info_t`, `mdu_bitmap_file_t`, `mdu_param_t`.
- Risks/study notes: this is the control-plane counterpart to `md_p.h`; many fields are `int`/`unsigned int` rather than fixed-width types, so old ABI assumptions matter; some commands are explicitly obsolete or historical.

## `sources/bpf-next/include/uapi/linux/random.h`
- Purpose/integration: ioctl and flag definitions for the kernel RNG plus one newer struct for vDSO-style `vgetrandom` state allocation.
- Key symbols/deps: depends on `linux/types.h`, `linux/ioctl.h`, `linux/irqnr.h`; defines `RND*` ioctls, `struct rand_pool_info`, `GRND_*` flags for `getrandom(2)`, and `struct vgetrandom_opaque_params`.
- Risks/study notes: comments mark `RNDGETPOOL` as removed historically but constant remains; `GRND_RANDOM` is documented as having no effect in this snapshot, which is an important semantic note for userspace.

## `sources/bpf-next/include/uapi/linux/rds.h`
- Purpose/integration: large socket/UAPI surface for RDS transport, covering socket options, ioctl-style info queries, congestion notifications, RDMA control messages, tracing, and info dump record layouts.
- Key symbols/deps: depends on `linux/types.h`, `linux/socket.h`, `linux/in6.h`; defines SOL_RDS options, cmsg types, info-query IDs, many packed info structs for IPv4/IPv6 connections/messages/sockets, congestion monitor helpers, RDMA cookie/types/argument structs, atomic op args, completion notifications, and zero-copy cookie structs.
- Risks/study notes: this header mixes network byte order fields, packed structs, pointer-as-integer addresses, and transport-specific semantics; RDMA-related flags are reused across multiple structs and must be interpreted consistently.

## `sources/bpf-next/include/uapi/linux/reboot.h`
- Purpose/integration: constants for the `reboot(2)` syscall magic values and reboot command selectors.
- Key symbols/deps: defines `LINUX_REBOOT_MAGIC1`, `MAGIC2*`, and command constants like `LINUX_REBOOT_CMD_RESTART`, `POWER_OFF`, `KEXEC`, `SW_SUSPEND`.
- Risks/study notes: pure numeric ABI; incorrect magic or command values fail the syscall, so these constants are the whole contract.

## `sources/bpf-next/include/uapi/linux/remoteproc_cdev.h`
- Purpose/integration: minimal char-device ioctl ABI for remoteproc lifecycle behavior on device release.
- Key symbols/deps: depends on `linux/ioctl.h` and `linux/types.h`; defines magic `0xB7` and ioctls `RPROC_SET_SHUTDOWN_ON_RELEASE` / `RPROC_GET_SHUTDOWN_ON_RELEASE`.
- Risks/study notes: surface is intentionally tiny; the only exposed state is a boolean-like integer policy, so integration is straightforward.

## `sources/bpf-next/include/uapi/linux/resource.h`
- Purpose/integration: userspace resource accounting/limits ABI: `rusage`, `rlimit`, priorities, and inclusion of arch-specific resource numbers.
- Key symbols/deps: depends on `linux/time_types.h`, `linux/types.h`, and `asm/resource.h`; defines `RUSAGE_*`, `struct rusage`, `struct rlimit`, `struct rlimit64`, `RLIM64_INFINITY`, priority classes, `_STK_LIM`, and `MLOCK_LIMIT`.
- Risks/study notes: actual `RLIMIT_*` numbers come from the arch include; `struct rusage` still uses old timeval-based fields, preserving longstanding ABI rather than modern timespec forms.

## `sources/bpf-next/include/uapi/linux/rfkill.h`
- Purpose/integration: `/dev/rfkill` userspace event/control ABI plus the newer opt-in extended-event format.
- Key symbols/deps: depends on `linux/types.h`; defines rfkill states, device types, operation enums, hard-block reasons, packed `struct rfkill_event`, `struct rfkill_event_ext`, and ioctls `RFKILL_IOCTL_NOINPUT` / `RFKILL_IOCTL_MAX_SIZE`.
- Risks/study notes: the long extensibility comment is the key study item: old transparent struct extension failed in practice, so extended messages now require explicit ioctl opt-in and tolerant short-read/short-write behavior.

## `sources/bpf-next/include/uapi/linux/rio_cm_cdev.h`
- Purpose/integration: char-device ioctl ABI for RapidIO channelized messaging.
- Key symbols/deps: depends on `linux/types.h`; defines channel/message/accept structs and `RIO_CM_*` ioctls for endpoint listing, channel creation/bind/listen/accept/connect/send/receive, and mport listing.
- Risks/study notes: timeout semantics are encoded in comments (`0 = blocking`); ABI is simple ioctl-plus-struct, with no explicit packing annotations, so native alignment is part of the contract.

## `sources/bpf-next/include/uapi/linux/rio_mport_cdev.h`
- Purpose/integration: broader RapidIO master-port char-device UAPI for maintenance transactions, doorbells/portwrites, inbound/outbound mapping, DMA memory, transfers, async waits, and device add/remove.
- Key symbols/deps: depends on `linux/ioctl.h` and `linux/types.h`; defines many capability flags, properties/event/filter/mapping/DMA/transfer structs, enums for sync/dir/exchange methods, and a large ioctl table under magic `'m'`.
- Risks/study notes: several structs pass userspace addresses and handles as `__u64`, so pointer-width correctness matters; transfer semantics are rich and rely heavily on comments for meaning, especially around exchange methods and async completion.
