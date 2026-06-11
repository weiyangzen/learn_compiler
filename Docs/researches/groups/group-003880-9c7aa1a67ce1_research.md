## `sources/bpf-next/include/uapi/linux/rkisp1-config.h`
- Purpose: large UAPI contract for Rockchip ISP1 image pipeline configuration, statistics, and newer extensible block-based parameter buffers. It defines both legacy monolithic `rkisp1_params_cfg`/`rkisp1_stat_buffer` and extensible `rkisp1_ext_params_*` ABI.
- Important symbols/config: module bitmasks `RKISP1_CIF_ISP_MODULE_*`, stats bitmasks `RKISP1_CIF_ISP_STAT_*`, hardware-version enum `rkisp1_cif_isp_version`, many per-block size/limit macros, and `RKISP1_EXT_PARAMS_MAX_SIZE` for the variable block buffer upper bound.
- Dependencies/integration: depends on `linux/types.h` and `linux/media/v4l2-isp.h`; user space must align with media device `hw_revision` to interpret version-dependent array lengths for AE, histogram, and gamma tables.
- ABI details: many structs embed fixed-size arrays sized to the maximum supported hardware revision, with comments explaining how much is valid on v10 vs v12+. Extensible blocks are `aligned(8)` and reuse generic `v4l2_isp_params_block_header`.
- Risks: version-sensitive arrays are easy to mis-size; bitfield-style packing is encoded manually through macros rather than C bitfields, so callers must shift/mask correctly. `RKISP1_EXT_PARAMS_MAX_SIZE` is a sum of struct sizes and must track new block additions exactly.
- Study notes: treat this header as a hardware-facing ABI map; the key mental model is “measurement config + processing config + stats output + extensible per-block replacement path”.

## `sources/bpf-next/include/uapi/linux/romfs_fs.h`
- Purpose: minimal on-disk ROMFS layout definitions for superblock and inode parsing.
- Important symbols/config: magic words `ROMSB_WORD0/1`, `ROMFS_MAGIC`, inode type mask `ROMFH_TYPE`, file-kind constants `ROMFH_*`, and alignment constants `ROMFH_SIZE/PAD/MASK`.
- Dependencies/integration: uses `linux/fs.h` for `BLOCK_SIZE`/`BLOCK_SIZE_BITS`; on-disk numeric fields are big-endian `__be32`.
- Risks: flexible-array `name[]` means callers must derive record boundaries manually; low 4 bits of `romfs_inode.next` contain type/exec flags, so naïve use as an offset is wrong.
- Study notes: this is a raw filesystem format header, not a runtime VFS API.

## `sources/bpf-next/include/uapi/linux/route.h`
- Purpose: legacy IPv4 routing ioctl ABI for `SIOCADDRT`/`SIOCDELRT`.
- Important symbols/config: `struct rtentry` plus route flags `RTF_*` such as `RTF_GATEWAY`, `RTF_HOST`, `RTF_MTU`, `RTF_REJECT`.
- Dependencies/integration: uses `struct sockaddr` from `linux/if.h`; this sits beside older socket-ioctl route management, distinct from rtnetlink.
- Risks: highly legacy ABI with padding members and an overloaded `rt_mtu`/`rt_mss` compatibility alias; field sizes are architecture-dependent (`unsigned long`, pointers), so this is fragile across compat layers.
- Study notes: useful mainly for understanding historical route configuration; modern tooling usually prefers netlink in `rtnetlink.h`.

## `sources/bpf-next/include/uapi/linux/rpl.h`
- Purpose: UAPI for IPv6 RPL Source Routing header layout.
- Important symbols/config: `struct ipv6_rpl_sr_hdr` with endian-dependent packed bitfields for `cmpri/cmpre/pad`, plus flexible array union for segment data.
- Dependencies/integration: depends on `asm/byteorder.h`, `linux/in6.h`; intended for constructing/parsing RPL SRH payloads.
- Risks: packed bitfields are endianness-sensitive and easy to misuse; callers must choose `rpl_segaddr` vs `rpl_segdata` interpretation based on header compression rules.
- Study notes: unlike SRv6 `seg6.h`, this is RPL-specific compressed-routing format.

## `sources/bpf-next/include/uapi/linux/rpl_iptunnel.h`
- Purpose: netlink attribute identifiers/helpers for RPL tunnel encapsulation.
- Important symbols/config: attribute enum `RPL_IPTUNNEL_*` and `RPL_IPTUNNEL_SRH_SIZE(srh)` helper.
- Dependencies/integration: pairs with `rpl.h` headers carried inside tunnel attributes.
- Risks: `hdrlen` is in 8-octet units minus one; the macro encodes that convention and callers must not substitute raw byte lengths.
- Study notes: very small glue header; main value is the size helper.

## `sources/bpf-next/include/uapi/linux/rpmsg.h`
- Purpose: character-device ioctl ABI for RPMsg endpoint/service management.
- Important symbols/config: `struct rpmsg_endpoint_info`, wildcard `RPMSG_ADDR_ANY`, and ioctls for create/destroy endpoint/device plus flow-control state.
- Dependencies/integration: uses `_IO*` ioctl encoding; integrates with rpmsg char devices exposed to user space.
- Risks: one comment has a typo (“rmpsg”); `RPMSG_SET_INCOMING_FLOWCONTROL` uses `_IOR`, so callers must follow driver semantics rather than assume write direction from the name.
- Study notes: endpoint creation is name/src/dst driven; lifetime is explicit through destroy/release ioctls.

## `sources/bpf-next/include/uapi/linux/rpmsg_types.h`
- Purpose: defines endian/bitwise-tagged scalar types used in RPMsg protocol structs elsewhere.
- Important symbols/config: `__rpmsg16`, `__rpmsg32`, `__rpmsg64`.
- Dependencies/integration: depends only on `linux/types.h`; intended for protocol-layout headers to distinguish wire values from host integers.
- Risks: semantic safety relies on sparse/bitwise annotations; plain C compilers do not enforce much.
- Study notes: this is a type-tagging convenience header, not a protocol definition by itself.

## `sources/bpf-next/include/uapi/linux/rseq.h`
- Purpose: UAPI for restartable sequences registration and per-thread shared control area.
- Important symbols/config: `struct rseq_cs`, `struct rseq`, CPU-id sentinel enums, `RSEQ_FLAG_*`, `RSEQ_CS_FLAG_*`, and `struct rseq_slice_ctrl` for time-slice extension state.
- Dependencies/integration: used with the `rseq` syscall and auxvec-provided feature/alignment sizes; includes byteorder only for broader arch consistency.
- ABI details: `struct rseq` is size-versioned by allocation size, 32-byte aligned, and extensible via trailing `end[]`; comments precisely define single-copy atomicity expectations.
- Risks: this header is extremely ABI-sensitive: field alignment, per-thread ownership, and feature-size rules matter. Historical flag bits remain defined but unsupported.
- Study notes: the key concept is shared kernel/userspace state used to validate short critical sections against CPU migration/preemption.

## `sources/bpf-next/include/uapi/linux/rtc.h`
- Purpose: generic RTC userspace ABI for time, alarms, PLL correction, feature/parameter queries, and voltage-low reporting.
- Important symbols/config: `struct rtc_time`, `rtc_wkalrm`, `rtc_pll_info`, `rtc_param`; ioctl set `RTC_*`; feature IDs `RTC_FEATURE_*`; backup switch mode constants `RTC_BSM_*`.
- Dependencies/integration: standard ioctl-based `/dev/rtc*` interface; `_BITUL` is used for voltage-low flags.
- Risks: ioctl numbers overlap numerically across different command families but are differentiated by direction/type; `rtc_param` unions require correct interpretation from `param`.
- Study notes: header mixes legacy MC146818-style controls with newer generic parameter querying.

## `sources/bpf-next/include/uapi/linux/rtnetlink.h`
- Purpose: central netlink ABI for routing, link, address, neighbour, tc, nexthop, tunnel, and multicast event messaging.
- Important symbols/config: huge `RTM_*` message enum, attribute container `struct rtattr` and `RTA_*` macros, routing objects (`rtmsg`, `rtnexthop`, `rta_cacheinfo`, `ifinfomsg`, `tcmsg`), group enums `RTNLGRP_*`, and many attribute enums (`RTA_*`, `TCA_*`, etc.).
- Dependencies/integration: builds on `netlink.h`, `if_link.h`, `if_addr.h`, `neighbour.h`; this is the ABI consumed by `iproute2`-style tooling.
- ABI details: every nested family uses length/alignment macros; several old userspace multicast constants remain under `#ifndef __KERNEL__` for compatibility.
- Risks: extremely dense ABI surface with many extensible enums; parsers must honor alignment and unknown-attribute skipping. Some fields are overloaded (`tcm_parent` / `tcm_block_index`).
- Study notes: learn the repeated pattern: netlink header -> family-specific fixed header -> aligned `rtattr` stream.

## `sources/bpf-next/include/uapi/linux/rxrpc.h`
- Purpose: UAPI for AF_RXRPC addresses, socket options, control messages, security levels, abort codes, and challenge metadata.
- Important symbols/config: `sockaddr_rxrpc`, socket opts `RXRPC_*`, cmsg type enum `rxrpc_cmsg_type`, security level/index constants, many abort code namespaces, and challenge structs `rxrpc_challenge`/`rxgk_challenge`.
- Dependencies/integration: uses IPv4/IPv6 socket address types; integrates with sendmsg/recvmsg control-message workflows.
- Risks: many negative local abort codes coexist with large positive protocol/security abort spaces; applications must not conflate them. Some options are deprecated (`RXRPC_EXCLUSIVE_CONNECTION`).
- Study notes: this header is more protocol-control oriented than data-structure heavy; the cmsg enum is the main operational map.

## `sources/bpf-next/include/uapi/linux/sched.h`
- Purpose: userspace scheduler/cloning ABI constants plus `clone3()` argument struct.
- Important symbols/config: clone/unshare flags `CLONE_*`, `UNSHARE_EMPTY_MNTNS`, `struct clone_args`, clone-args size version constants, scheduling policies `SCHED_*`, and sched_attr flag bits `SCHED_FLAG_*`.
- Dependencies/integration: consumed by `clone`, `clone3`, `unshare`, `sched_setattr`, `sched_getattr`.
- Risks: classic clone flags are 32-bit while newer `clone3` flags extend into upper 64 bits; callers must use the right syscall/struct version. Some flags are mutually constrained by kernel semantics not expressed here.
- Study notes: `clone_args` is explicitly size-versioned for forward compatibility; userspace should pass the struct size it understands.

## `sources/bpf-next/include/uapi/linux/sched/types.h`
- Purpose: extensible scheduling-attribute struct for `sched_setattr/getattr`.
- Important symbols/config: `struct sched_attr`, size constants `SCHED_ATTR_SIZE_VER0/VER1`.
- Dependencies/integration: complements policy/flag constants from `sched.h`; encapsulates normal, RT, deadline, and utilization-clamp fields in one ABI.
- Risks: forward/backward compatibility depends on correct `size`; later fields may be absent on older kernels. `sched_util_min/max` use `-1` reset semantics despite unsigned storage expectations at API boundary.
- Study notes: good example of Linux size-versioned syscall structs.

## `sources/bpf-next/include/uapi/linux/scif_ioctl.h`
- Purpose: ioctl ABI for Intel MIC SCIF endpoints, messaging, memory registration, DMA-like copies, and fencing.
- Important symbols/config: endpoint/port structs (`scif_port_id`, `scifioctl_connect`, etc.) and ioctl set `SCIF_*`.
- Dependencies/integration: pure ioctl header; user space talks to SCIF device files/endpoints using these descriptors.
- Risks: many members are raw user pointers encoded as `__u64`; 32/64-bit compat handling must be exact. Several structs mix signed offsets with unsigned lengths.
- Study notes: the API is transport-like plus registered-memory operations, closer to RDMA semantics than normal sockets.

## `sources/bpf-next/include/uapi/linux/screen_info.h`
- Purpose: packed boot-time video/firmware display descriptor shared from early boot/setup code.
- Important symbols/config: `struct screen_info` field offsets are annotated in comments; video type constants `VIDEO_TYPE_*`, `VIDEO_FLAGS_NOCURSOR`, capability bits `VIDEO_CAPABILITY_*`.
- Dependencies/integration: consumed by low-level boot, framebuffer, EFI, and architecture setup paths.
- Risks: packed layout and fixed offsets are ABI-critical; fields like `lfb_base` plus `ext_lfb_base`/capability bits require combining for 64-bit framebuffers.
- Study notes: this is effectively a firmware handoff record, not a general graphics API.

## `sources/bpf-next/include/uapi/linux/sctp.h`
- Purpose: very large SCTP sockets API header covering socket options, ancillary data, notifications, association/address/query structs, PR-SCTP, auth, reconfiguration, and stats.
- Important symbols/config: option IDs `SCTP_*`, assoc ID type `sctp_assoc_t`, send/recv cmsg structs (`sctp_sndinfo`, `sctp_rcvinfo`, etc.), notification union `sctp_notification`, and many per-feature structs (`sctp_paddrparams`, `sctp_status`, `sctp_info`, `sctp_assoc_stats`).
- Dependencies/integration: sits on top of `linux/socket.h`; used by `setsockopt`, `getsockopt`, `sendmsg`, `recvmsg`, and notification parsing.
- ABI details: many structs are packed/aligned for sockaddr storage embedding; extensible variable-length tails are used in auth keys, address lists, reset events, etc.
- Risks: this header mixes old and new APIs heavily; some fields/options are compatibility aliases or deprecated. Notification types and cmsg types must not be confused.
- Study notes: organize it mentally into groups: socket options, send/recv ancillary data, event notifications, association/address management, and statistics.

## `sources/bpf-next/include/uapi/linux/seccomp.h`
- Purpose: seccomp syscall/filter/notifier UAPI.
- Important symbols/config: seccomp modes `SECCOMP_MODE_*`, operations `SECCOMP_SET_MODE_*`, filter flags, return-action encodings `SECCOMP_RET_*`, `struct seccomp_data`, notification structs (`seccomp_notif`, `seccomp_notif_resp`, `seccomp_notif_addfd`), and notification ioctls.
- Dependencies/integration: used by `prctl(PR_SET_SECCOMP)` and `seccomp()` syscall; user notification path uses dedicated fd ioctls.
- Risks: action values are ordered by signed priority, so custom logic must preserve upper/lower-bit semantics. `SECCOMP_USER_NOTIF_FLAG_CONTINUE` is explicitly unsafe for security enforcement due to TOCTOU.
- Study notes: the header documents the security model well; the notifier path is supervisory, not a sandbox bypass-proof policy engine.

## `sources/bpf-next/include/uapi/linux/securebits.h`
- Purpose: bit assignments for per-process securebits capability/exec behavior controls.
- Important symbols/config: `SECBIT_*` macros, base indices `SECURE_*`, aggregate masks `SECURE_ALL_BITS`, `SECURE_ALL_LOCKS`, `SECURE_ALL_UNPRIVILEGED`.
- Dependencies/integration: used with capability/security control syscalls/prctl paths.
- Risks: each feature consumes two bits (value + lock); userspace must set both correctly if immutability is desired.
- Study notes: notable modern additions are `SECURE_EXEC_RESTRICT_FILE` and `SECURE_EXEC_DENY_INTERACTIVE`.

## `sources/bpf-next/include/uapi/linux/sed-opal.h`
- Purpose: ioctl ABI for TCG Opal self-encrypting drive management.
- Important symbols/config: key/user/lock enums, `struct opal_key`, session/range structs, MBR control structs, geometry/discovery structs, and large ioctl set `IOC_OPAL_*`.
- Dependencies/integration: block/SED management tools use this to configure locking ranges, credentials, secure erase, MBR shadowing, and table reads/writes.
- Risks: many commands carry sensitive key material inline in fixed buffers; wrong `key_type` or `key_len` handling is dangerous. Some members are user pointers stored as integers (`data` in shadow/table/discovery ops).
- Study notes: the API is stateful around “sessions” and locking ranges; `OPAL_MAX_LRS` and range-list structs are central for SUM/range operations.

## `sources/bpf-next/include/uapi/linux/seg6.h`
- Purpose: base SRv6 Segment Routing Header definition and TLV constants.
- Important symbols/config: `struct ipv6_sr_hdr`, flag bits `SR6_FLAG1_*`, TLV type IDs `SR6_TLV_*`, `sr_has_hmac()` helper, and `struct sr6_tlv`.
- Dependencies/integration: included by SEG6 tunnel/local/HMAC headers and by userspace netlink configuration tools.
- Risks: `segments[]` is a flexible array and `hdrlen` is in 8-byte units; parsers must calculate total length correctly.
- Study notes: this is the common SRH wire-format anchor for the rest of the SEG6 headers.

## `sources/bpf-next/include/uapi/linux/seg6_genl.h`
- Purpose: generic-netlink family definition for SRv6 HMAC and tunnel source configuration.
- Important symbols/config: family name/version, attribute enum `SEG6_ATTR_*`, command enum `SEG6_CMD_*`.
- Dependencies/integration: userspace generic-netlink tools rely on these IDs to talk to the SEG6 family.
- Risks: bare enums only; type/length expectations live in kernel-side policy, so callers need matching implementation knowledge.
- Study notes: small control-plane header, separate from route attribute APIs.

## `sources/bpf-next/include/uapi/linux/seg6_hmac.h`
- Purpose: SRv6 HMAC TLV layout and algorithm IDs.
- Important symbols/config: `SEG6_HMAC_SECRET_LEN`, `SEG6_HMAC_FIELD_LEN`, `struct sr6_tlv_hmac`, and `SEG6_HMAC_ALGO_*`.
- Dependencies/integration: builds on `seg6.h` TLV header and is used with SRH HMAC TLVs and generic-netlink HMAC key config.
- Risks: mixed endianness (`__be32 hmackeyid`) and packed TLV interpretation matter for interoperable wire encoding.
- Study notes: the TLV payload is fixed-size once the TLV header is present.

## `sources/bpf-next/include/uapi/linux/seg6_iptunnel.h`
- Purpose: route attribute definitions for SRv6 tunnel encapsulation.
- Important symbols/config: attribute enum `SEG6_IPTUNNEL_*`, `struct seg6_iptunnel_encap`, size helper `SEG6_IPTUN_ENCAP_SIZE`, and encapsulation mode enum.
- Dependencies/integration: used in route netlink attributes when attaching SRH encapsulation to routes.
- Risks: helper dereferences `srh` flexible-array pointer layout; callers must provide a fully initialized contiguous object.
- Study notes: modes distinguish inline insertion vs full encap and L2 encap variants.

## `sources/bpf-next/include/uapi/linux/seg6_local.h`
- Purpose: route attribute/action definitions for SRv6 local processing behaviors.
- Important symbols/config: top-level attribute enum `SEG6_LOCAL_*`, behavior IDs `SEG6_LOCAL_ACTION_*`, BPF program attribute enum, counter attribute enum, and flavor attribute/operation enums.
- Dependencies/integration: used with rtnetlink route configuration for local SRv6 endpoints and behaviors.
- Risks: actions are numeric ABI and must remain stable; behavior-specific required attributes are not encoded here, so userspace must know which combos are valid.
- Study notes: `END*` behavior family plus optional flavors/counters are the main conceptual grouping.

## `sources/bpf-next/include/uapi/linux/selinux_netlink.h`
- Purpose: SELinux netlink event/message definitions.
- Important symbols/config: message types `SELNL_MSG_*`, multicast groups/macros `SELNLGRP_*`, and payload structs `selnl_msg_setenforce` / `selnl_msg_policyload`.
- Dependencies/integration: used by userland listeners for SELinux enforcement-mode and policy-load notifications.
- Risks: tiny ABI surface, but legacy userspace group bitmasks and enum groups coexist and should not be conflated.
- Study notes: only AVC-related multicast group is exposed here.

## `sources/bpf-next/include/uapi/linux/sem.h`
- Purpose: SysV semaphore UAPI definitions.
- Important symbols/config: `SEM_UNDO`, `GET*`/`SET*`/`SEM_STAT*` commands, `struct sembuf`, `union semun`, `struct seminfo`, and default limits `SEMMNI`, `SEMMSL`, `SEMOPM`, `SEMVMX`.
- Dependencies/integration: builds on `linux/ipc.h` and architecture `asm/sembuf.h` for 64-bit data structures.
- Risks: `struct semid_ds` is marked obsolete and contains kernel-internal pointer fields only for compatibility; modern code should prefer the 64-bit variants from included asm header.
- Study notes: `SEMOPM` comment explains why the default is conservative due to kernel allocation fragmentation risk.

## `sources/bpf-next/include/uapi/linux/serial.h`
- Purpose: serial-port userspace configuration ABI, including classic `setserial`, RS485, and ISO7816 control structs.
- Important symbols/config: `struct serial_struct`, port type constants `PORT_*` up to `PORT_RSA`, I/O mode constants `SERIAL_IO_*`, `serial_icounter_struct`, `serial_rs485`, `serial_iso7816`.
- Dependencies/integration: used through tty/serial ioctls; includes `tty_flags.h` and `_BITUL`-based flag definitions.
- Risks: old `serial_struct` contains raw kernel-mapped addresses/pointers and many legacy fields. `serial_rs485` overlays padding with addressing-mode fields via union, so zeroing and flag gating matter.
- Study notes: this file mixes very old 8250-centric ABI with newer structured feature controls.

## `sources/bpf-next/include/uapi/linux/serial_core.h`
- Purpose: extends userspace-visible UART type IDs beyond the historical set in `serial.h`.
- Important symbols/config: additional `PORT_*` identifiers for many SoC and vendor UART implementations plus `PORT_GENERIC = -1`.
- Dependencies/integration: directly includes `serial.h`; these numeric IDs are consumed by serial tools inspecting `serial_struct.type`.
- Risks: comments state values 0-19 are frozen for BusyBox `setserial` compatibility; renumbering is ABI-breaking.
- Study notes: mostly an ID catalog, not behavior-defining code.

## `sources/bpf-next/include/uapi/linux/serial_reg.h`
- Purpose: exhaustive register-offset and bit-definition map for 8250-compatible UARTs and many extensions.
- Important symbols/config: standard regs `UART_RX/TX/IER/IIR/FCR/LCR/MCR/LSR/MSR`, trigger level bits, extended-feature regs (`EFR`, `FCTR`, `ICR`, etc.), vendor-specific extras for RSA, OMAP, Altera, DA830.
- Dependencies/integration: low-level UART drivers, tools, and hardware-facing code use these symbolic offsets/bit masks.
- Risks: some registers share offsets depending on mode (`DLAB`, config mode A/B, vendor extension modes); wrong access mode yields nonsense. This is register-level ABI, not syscall ABI.
- Study notes: the header documents mode-dependent multiplexing well; treat it as a datasheet companion.

## `sources/bpf-next/include/uapi/linux/serio.h`
- Purpose: userspace-visible serio bus ioctl, interrupt flags, bus types, and protocol IDs.
- Important symbols/config: `SPIOCSTYPE`, interrupt/status flags `SERIO_*`, transport types (`SERIO_8042`, `SERIO_RS232`, etc.), and protocol/device IDs for many keyboards, mice, tablets, and specialty devices.
- Dependencies/integration: ioctl-based configuration of serio devices and protocol identification.
- Risks: protocol values are plain numeric constants with no type-safety; same `SERIO_*` prefix is used for different conceptual groups.
- Study notes: this is mostly an enumeration namespace for serio drivers and user tools.

## `sources/bpf-next/include/uapi/linux/sev-guest.h`
- Purpose: userspace ioctl ABI for AMD SEV-SNP guest attestation reports and derived-key requests.
- Important symbols/config: `snp_report_req/resp`, `snp_derived_key_req/resp`, `snp_guest_request_ioctl`, `snp_ext_report_req`, request ioctls `SNP_GET_*`, and error-composition macros `SNP_GUEST_ERR(...)`.
- Dependencies/integration: guest userspace passes request/response buffer addresses to the SEV guest driver; error split distinguishes VMM vs firmware failures.
- Risks: the header uses `GENMASK_ULL` and `u64`-style macro casts without including the headers that define them in the visible snippet, so inclusion order matters elsewhere. Reserved bytes must be zeroed.
- Study notes: `msg_version` must be non-zero, and the driver ABI is pointer-based through `req_data`/`resp_data`.

## `sources/bpf-next/include/uapi/linux/shm.h`
- Purpose: SysV shared-memory UAPI definitions and defaults.
- Important symbols/config: default limits `SHMMIN/SHMMNI/SHMMAX/SHMALL`, attach/get flags `SHM_RDONLY`, `SHM_RND`, `SHM_HUGETLB`, hugepage encodings `SHM_HUGE_*`, ctl commands `SHM_LOCK/UNLOCK`, `SHM_STAT*`, and info structs.
- Dependencies/integration: includes `ipc.h`, `errno.h`, and hugepage encoding definitions from `asm-generic/hugetlb_encode.h`.
- Risks: obsolete `struct shmid_ds` is compatibility-only and contains pointer placeholders. Hugepage size selection is encoded into flag bits and must match hugetlb conventions.
- Study notes: comments explain why limit defaults are chosen just below overflow-prone maxima.

## `sources/bpf-next/include/uapi/linux/signal.h`
- Purpose: small wrapper exporting common signal-stack flags atop arch-specific signal headers.
- Important symbols/config: `SS_ONSTACK`, `SS_DISABLE`, `SS_AUTODISARM`, `SS_FLAG_BITS`.
- Dependencies/integration: pulls in `asm/signal.h` and `asm/siginfo.h`; used with alternate signal stack APIs.
- Risks: real signal ABI is arch-defined in the included asm headers; this file is only the common supplement.
- Study notes: `SS_AUTODISARM` is the modern subtlety worth remembering.

## `sources/bpf-next/include/uapi/linux/signalfd.h`
- Purpose: signalfd userspace ABI for file-descriptor-based signal delivery.
- Important symbols/config: flags `SFD_CLOEXEC`, `SFD_NONBLOCK`, and fixed-size `struct signalfd_siginfo`.
- Dependencies/integration: maps signal delivery into `read(2)` records; uses `fcntl` flag values directly.
- Risks: struct size is intentionally frozen/padded to 128 bytes; consumers must not assume exact overlap with `siginfo_t`. Comment typo says “strcture”.
- Study notes: this is a read ABI, so fixed-width field choices are deliberate for compat stability.

## `sources/bpf-next/include/uapi/linux/smc.h`
- Purpose: generic-netlink and socket-option UAPI for Shared Memory Communications (SMC-R/SMC-D) control-plane data.
- Important symbols/config: PNET table attrs/commands, generic netlink family names, many nested attribute enums for system info, link-group info, device info, stats, fallback stats, UEID/SEID tables, and socket option `SMC_LIMIT_HS`.
- Dependencies/integration: consumed by netlink management tools inspecting SMC topology, stats, and identity tables.
- Risks: attribute space is large and nested; correct type interpretation is external to the enum lists. ABI is netlink-policy-driven, so unknown attrs must be ignored safely.
- Study notes: there are effectively two families here: `SMC_PNETID` for PNET mapping and `SMC_GEN_NETLINK` for diagnostics/configuration.

## `sources/bpf-next/include/uapi/linux/smc_diag.h`
- Purpose: socket-diagnostic netlink ABI for SMC sockets and links.
- Important symbols/config: `smc_diag_req`, `smc_diag_msg`, mode enum (`SMCR`, fallback TCP, `SMCD`), extension IDs, connection cursor/info structs, link-group info, fallback reason, and SMC-D DMB info.
- Dependencies/integration: extends inet_diag-style inspection with SMC-specific payloads; depends on `inet_diag.h` and RDMA `ib_user_verbs.h`.
- Risks: some fixed-size textual/binary fields use plain byte arrays (`gid[40]`), so callers need kernel-side formatting conventions. Extensions are optional and negotiated through `diag_ext`.
- Study notes: main model is base socket identity plus optional transport-specific nested diagnostics.

## `sources/bpf-next/include/uapi/linux/smiapp.h`
- Purpose: tiny V4L2-facing constant list for SMIA/SMIA++ sensor test-pattern modes.
- Important symbols/config: `V4L2_SMIAPP_TEST_PATTERN_MODE_*`.
- Dependencies/integration: expected to pair with V4L2 controls in camera-sensor drivers.
- Risks: only numeric mode IDs are defined here; semantics live in driver/control handling.
- Study notes: this is purely an enum namespace.

## `sources/bpf-next/include/uapi/linux/snmp.h`
- Purpose: enumerates kernel MIB counter indices for IP, ICMP, ICMPv6, TCP, UDP, Linux-private, XFRM, and TLS stats.
- Important symbols/config: many `*_MIB_*` enums plus max markers like `__TCP_MIB_MAX`, `__LINUX_MIB_MAX`, `__LINUX_MIB_TLSMAX`.
- Dependencies/integration: kernel stat tables and procfs/snmp exporters depend on stable index order rather than named structs.
- Risks: enum order is ABI-like for any table indexed by these constants; comments note some fast-path counters are intentionally grouped for cache locality, so reordering matters.
- Study notes: this header is an index catalog, not a wire format; understanding it helps map `/proc/net/snmp` style counters to internal names.

## `sources/bpf-next/include/uapi/linux/sock_diag.h`
- Purpose: generic socket-diagnostic netlink request basics and shared meminfo/BPF-storage attribute IDs.
- Important symbols/config: request types `SOCK_DIAG_BY_FAMILY`, `SOCK_DESTROY`, `struct sock_diag_req`, `SK_MEMINFO_*`, destruction multicast groups `SKNLGRP_*`, and BPF storage request/response enums.
- Dependencies/integration: base header for family-specific diag protocols such as inet_diag and smc_diag.
- Risks: there is an apparent typo in `SK_DIAB_BPF_STORAGE_REP_MAX`; consumers should use exactly what the header exports for compatibility.
- Study notes: small foundation header; family-specific headers supply the real payloads.

## `sources/bpf-next/include/uapi/linux/socket.h`
- Purpose: common socket ABI primitives shared across networking UAPIs.
- Important symbols/config: `__kernel_sa_family_t`, fixed-size/aligned `__kernel_sockaddr_storage`, socket buffer lock flags, and TX rehash policy constants.
- Dependencies/integration: many other headers embed this storage/family type.
- Risks: `__kernel_sockaddr_storage` uses anonymous union/struct for alignment control; consumers relying on exact layout should treat `_K_SS_MAXSIZE` as ABI.
- Study notes: intentionally minimal common substrate, distinct from libc `sys/socket.h` convenience APIs.
