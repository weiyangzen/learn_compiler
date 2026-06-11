## `sources/bpf-next/include/uapi/linux/media/raspberrypi/pisp_be_config.h`
- Purpose: UAPI for Raspberry Pi PiSP back-end configuration; defines the full processing graph, per-block register payloads, tile descriptors, buffer address layouts, alignment rules, and multi-tile wrapper structs exposed to userspace.
- Important symbols/deps: Pulls in [`pisp_common.h`](#) for shared format/compress/BLC/WBG structs; key enums are `pisp_be_bayer_enable`, `pisp_be_rgb_enable`, `pisp_be_dirty`, `pisp_be_transform`, and `pisp_tile_edge`; top-level ABI is `struct pisp_be_config`, tiled ABI is `struct pisp_be_tiles_config`, with fixed fanout via `PISP_BACK_END_NUM_OUTPUTS`, `PISP_BACK_END_NUM_TILES`, many LUT sizes, and pervasive `__attribute__((packed))`.
- Integration/risk/study notes: This is a binary contract, so field order, widths, packing, and array sizing are critical; “dirty” flags imply partial reprogramming support, while `*_extra` fields mix non-register metadata with hardware config; study the relationship between enable bits, format structs, tile offsets/phases, and per-output branches because mismatches here would produce corrupted DMA, bad tiling, or block misconfiguration.

## `sources/bpf-next/include/uapi/linux/media/raspberrypi/pisp_common.h`
- Purpose: Shared PiSP UAPI primitives used by both front-end and back-end headers: image format encoding, Bayer order, compression/decompression, black-level adjust, white-balance gain, and AXI settings.
- Important symbols/deps: `struct pisp_image_format_config` is the core format carrier; `enum pisp_image_format` encodes bit depth, planar layout, chroma subsampling, channel ordering, shifting, compression mode, HOG/integral/wallpaper flags, with helper macros such as `PISP_IMAGE_FORMAT_BPS(fmt)` and `PISP_IMAGE_FORMAT_COMPRESSED(fmt)`.
- Integration/risk/study notes: The `format` field is a packed bitfield ABI reused across PiSP blocks, so callers must compose flags consistently; macros embed semantics like “three-channel” and compression mode that downstream code likely branches on; `struct pisp_axi_config` differs from the BE-local AXI struct, so watch for similar names with different layouts.

## `sources/bpf-next/include/uapi/linux/media/raspberrypi/pisp_fe_config.h`
- Purpose: UAPI for Raspberry Pi PiSP front-end configuration, covering sensor/input ingest, decompression/decompanding, defect correction, statistics generation, optional crop/downscale/compress on two output branches, and related DMA settings.
- Important symbols/deps: Depends on `pisp_common.h` and `pisp_fe_statistics.h`; key control enum is `pisp_fe_enable` with branch-indexed helper macros, plus `pisp_fe_dirty`; top-level ABI is `struct pisp_fe_config`, which embeds stats/output/input buffers, block configs, per-output `struct pisp_fe_output_branch_config ch[2]`, and dirty flags.
- Integration/risk/study notes: Many fields are hardware-facing packed structs, so userspace/kernel must agree exactly on sizes and branch ordering; placeholder `spare1` shows ABI reservation for future decimate config; study the split between global enables, stats regions, output AXI config, and per-branch crop/downscale/compress because partial updates are driven by dirty masks.

## `sources/bpf-next/include/uapi/linux/media/raspberrypi/pisp_fe_statistics.h`
- Purpose: Defines binary layouts for FE-produced statistics buffers: AGC, AWB, CDAF, and floating zones.
- Important symbols/deps: Size macros (`PISP_FLOATING_STATS_NUM_ZONES`, `PISP_AGC_STATS_NUM_BINS`, `PISP_AWB_STATS_SIZE`, `PISP_CDAF_STATS_SIZE`) determine array footprints; aggregate ABI is `struct pisp_statistics`.
- Integration/risk/study notes: These structs are DMA/output buffer contracts, not just metadata; array sizes are large and fixed, so buffer allocation must match exactly; study how zone counts and row sums map to FE stats config fields in `pisp_fe_config.h`.

## `sources/bpf-next/include/uapi/linux/media/v4l2-isp.h`
- Purpose: Generic V4L2 ISP parameter-buffer ABI for extensible block-based configuration payloads.
- Important symbols/deps: `enum v4l2_isp_params_version` establishes versioning, `struct v4l2_isp_params_block_header` standardizes per-block headers and is `aligned(8)`, and `struct v4l2_isp_params_buffer` is a versioned flexible-array envelope using `__counted_by(data_size)`.
- Integration/risk/study notes: This header is intentionally driver-agnostic, leaving `type` and most flags driver-specific; block serialization is gapless and size-driven, so malformed `size`/`data_size` fields are the main parser risk; study this as the generic pattern that newer ISP drivers can adopt instead of fixed monolithic structs.

## `sources/bpf-next/include/uapi/linux/mei.h`
- Purpose: UAPI for Intel MEI character-device IOCTLs used to connect a file descriptor to a firmware client, enable notifications, and optionally use tagged channels.
- Important symbols/deps: Depends on `mei_uuid.h`; core IOCTLs are `IOCTL_MEI_CONNECT_CLIENT`, `IOCTL_MEI_NOTIFY_SET`, `IOCTL_MEI_NOTIFY_GET`, and `IOCTL_MEI_CONNECT_CLIENT_VTAG`; main data structs are `mei_client`, `mei_connect_client_data`, and vtag variants.
- Integration/risk/study notes: The connect IOCTLs use unions for in/out payload reuse, so caller interpretation depends on ioctl direction/state; tagged-channel support is optional and explicitly may return `-EOPNOTSUPP`; study the UUID/vtag connect flow and the lifetime rule that channel binding persists until `close()`.

## `sources/bpf-next/include/uapi/linux/mei_uuid.h`
- Purpose: Minimal UAPI type and constructors for little-endian UUIDs used by MEI.
- Important symbols/deps: Defines `uuid_le`, `UUID_LE(...)`, and `NULL_UUID_LE`; depends only on `<linux/types.h>`.
- Integration/risk/study notes: The macro materializes bytes in LE layout, so this is an ABI encoding helper rather than a generic UUID library; study this together with `mei.h` because MEI connect requests pass `uuid_le` directly.

## `sources/bpf-next/include/uapi/linux/membarrier.h`
- Purpose: Userspace API constants for the `membarrier(2)` syscall, including query, registration, expedited barriers, sync-core, and rseq-related operations.
- Important symbols/deps: `enum membarrier_cmd` is the command bitmask ABI; `enum membarrier_cmd_flag` currently exposes `MEMBARRIER_CMD_FLAG_CPU`.
- Integration/risk/study notes: Semantics are encoded almost entirely in comments, especially registration prerequisites and architecture-dependent support; commands are single-bit flags except `QUERY=0`, so feature probing is essential; study command/registration pairs and the CPU-targeted flag for rseq use.

## `sources/bpf-next/include/uapi/linux/memfd.h`
- Purpose: Flag definitions for `memfd_create(2)`, including sealing, huge pages, and execute/no-execute behavior.
- Important symbols/deps: Imports hugepage encodings from `asm-generic/hugetlb_encode.h`; key flags are `MFD_CLOEXEC`, `MFD_ALLOW_SEALING`, `MFD_HUGETLB`, `MFD_NOEXEC_SEAL`, `MFD_EXEC`, plus `MFD_HUGE_*`.
- Integration/risk/study notes: This is a pure constant header, but flag combinations matter for security and hugepage selection; `MFD_NOEXEC_SEAL` and `MFD_EXEC` are especially ABI-relevant policy toggles; study alongside `mman.h` because both reuse the hugetlb encoding scheme.

## `sources/bpf-next/include/uapi/linux/mempolicy.h`
- Purpose: UAPI constants for NUMA memory policy syscalls (`set_mempolicy`, `mbind`, `get_mempolicy`) and related reclaim controls.
- Important symbols/deps: Policy modes (`MPOL_*`), mode flags (`MPOL_F_*`), mbind flags (`MPOL_MF_*`), internal policy bits, and zone reclaim sysctl bits are all defined here.
- Integration/risk/study notes: Several namespaces of flags coexist and are intentionally passed in the same integer space, so mixing mode and operation flags incorrectly is an interface hazard; `MPOL_MF_LAZY` is explicitly unsupported; study which flags are userspace-settable versus internal-only.

## `sources/bpf-next/include/uapi/linux/mii.h`
- Purpose: Classic UAPI for MII/PHY register numbers, link advertisement bitfields, and the ioctl payload used by Ethernet PHY tooling.
- Important symbols/deps: Depends on `linux/types.h` and `linux/ethtool.h`; defines register addresses like `MII_BMCR`, register bit masks like `BMCR_*`, `BMSR_*`, advertisement/LPA fields, and `struct mii_ioctl_data`.
- Integration/risk/study notes: This header is a dense hardware bitfield catalog with overlapping semantics for copper, 1000BASE-X, and SGMII fields reusing the same bit positions; study register groups by register, not by macro name alone, to avoid conflating media types.

## `sources/bpf-next/include/uapi/linux/minix_fs.h`
- Purpose: On-disk UAPI layout definitions for Minix filesystem variants, including inode, superblock, and directory entry formats.
- Important symbols/deps: Defines V1/V2/V3 inode and superblock structs (`minix_inode`, `minix2_inode`, `minix_super_block`, `minix3_super_block`) plus constants like `MINIX_ROOT_INO`, link limits, and clean/error state bits.
- Integration/risk/study notes: These are raw disk-layout structs, so padding and integer widths are part of filesystem compatibility; some macros depend on external `BLOCK_SIZE`; study version differences carefully, especially 16-bit vs 32-bit fields and directory entry inode widths.

## `sources/bpf-next/include/uapi/linux/misc/bcm_vk.h`
- Purpose: UAPI for Broadcom Valkyrie device control: image loading, reset, and firmware-status register definitions.
- Important symbols/deps: `struct vk_image`, `struct vk_reset`, IOCTLs `VK_IOCTL_LOAD_IMAGE` and `VK_IOCTL_RESET`, plus BAR offsets and many `VK_FWSTS_*` status bits.
- Integration/risk/study notes: This mixes ioctl ABI with MMIO-visible firmware state definitions; userspace likely coordinates file-based image loading with polled firmware readiness bits; study the reset-reason nibble and `VK_FWSTS_READY` aggregate when reasoning about lifecycle.

## `sources/bpf-next/include/uapi/linux/mman.h`
- Purpose: UAPI constants and small structs for memory mapping/remapping plus cache-stat syscalls.
- Important symbols/deps: Includes arch-specific `asm/mman.h` and hugetlb encodings; defines `MREMAP_*`, `OVERCOMMIT_*`, `MAP_*`, hugepage selectors, and `struct cachestat_range`/`struct cachestat`.
- Integration/risk/study notes: Like `memfd.h`, this is flag-centric ABI; `MAP_SHARED_VALIDATE`, `MAP_DROPPABLE`, and hugepage encodings are the main non-legacy items visible here; study together with syscall manpages because actual semantics are not carried by the header.

## `sources/bpf-next/include/uapi/linux/mmc/ioctl.h`
- Purpose: IOCTL ABI for issuing raw MMC commands and command batches through block devices.
- Important symbols/deps: Core payloads are `struct mmc_ioc_cmd` and flexible-array `struct mmc_ioc_multi_cmd`; IOCTLs are `MMC_IOC_CMD` and `MMC_IOC_MULTI_CMD`; limits are `MMC_IOC_MAX_BYTES` and `MMC_IOC_MAX_CMDS`.
- Integration/risk/study notes: This is a low-level pass-through interface with explicit timeout overrides, post-sleep timing, and a 64-bit data pointer padded for 32/64-bit layout stability; reliable-write signaling overloads `write_flag` bit 31, which is easy to misuse.

## `sources/bpf-next/include/uapi/linux/mmtimer.h`
- Purpose: IOCTL definitions for the Intel/IA-PC multimedia timer device.
- Important symbols/deps: Defines `MMTIMER_GETOFFSET`, `GETRES`, `GETFREQ`, `GETBITS`, `MMAPAVAIL`, and `GETCOUNTER` on base `'m'`.
- Integration/risk/study notes: Entire ABI is ioctl-based and comment-documented, with optional vs required commands spelled out in prose; study this header mainly as a stable control surface rather than a complex data model.

## `sources/bpf-next/include/uapi/linux/module.h`
- Purpose: Exposes flags for `finit_module(2)`.
- Important symbols/deps: `MODULE_INIT_IGNORE_MODVERSIONS`, `MODULE_INIT_IGNORE_VERMAGIC`, `MODULE_INIT_COMPRESSED_FILE`.
- Integration/risk/study notes: Tiny header, but security/reproducibility implications are significant because flags alter version and compression handling of kernel modules; study alongside module-loading syscall behavior.

## `sources/bpf-next/include/uapi/linux/module_signature.h`
- Purpose: Defines the trailer marker and info block for appended kernel module signatures.
- Important symbols/deps: `MODULE_SIGNATURE_MARKER`, `enum module_signature_type`, and `struct module_signature` with algorithm/hash/id metadata and big-endian `sig_len`.
- Integration/risk/study notes: This is binary-file ABI for signed modules, not a runtime ioctl interface; endianness of `sig_len` and exact section ordering matter for parsers and tooling.

## `sources/bpf-next/include/uapi/linux/mount.h`
- Purpose: Large mount-related UAPI surface covering legacy mount flags, new mount API commands, mount attribute setting, and newer `statmount`/`listmount` query structs.
- Important symbols/deps: Contains classic `MS_*`, `OPEN_TREE_*`, `MOVE_MOUNT_*`, `fsconfig_command`, `MOUNT_ATTR_*`, `struct mount_attr`, `struct statmount`, `struct mnt_id_req`, and many `STATMOUNT_*` masks.
- Integration/risk/study notes: This header spans multiple generations of mount API, so study interfaces by syscall family; `statmount` is especially ABI-sensitive due to string offsets into the trailing flexible `str[]` area and versioned structure sizes.

## `sources/bpf-next/include/uapi/linux/mpls.h`
- Purpose: MPLS label-stack UAPI: label entry layout, reserved labels, and AF-specific link statistics attributes.
- Important symbols/deps: `struct mpls_label`, mask/shift macros for label/TC/S/TTL fields, reserved label constants, netlink stats enums, and `struct mpls_link_stats`.
- Integration/risk/study notes: Bitfield extraction assumes wire-format packing in a 32-bit big-endian entry; the stats attribute enums show how MPLS data nests inside `IFLA_STATS_AF_SPEC`; study both packet-format and netlink-stat halves separately.

## `sources/bpf-next/include/uapi/linux/mpls_iptunnel.h`
- Purpose: Netlink attribute IDs for MPLS tunnel encapsulation.
- Important symbols/deps: `MPLS_IPTUNNEL_DST`, `MPLS_IPTUNNEL_TTL`, and max enum bound.
- Integration/risk/study notes: Minimal schema-only header; its main value is documenting nested `RTA_ENCAP` attribute layout for route configuration.

## `sources/bpf-next/include/uapi/linux/mptcp.h`
- Purpose: Main MPTCP userspace ABI for socket options, per-connection info, per-subflow info, and address flags.
- Important symbols/deps: Includes both libc socket types when not in-kernel and generated `mptcp_pm.h`; key structs are `mptcp_info`, `mptcp_subflow_data`, `mptcp_subflow_addrs`, `mptcp_subflow_info`, and `mptcp_full_info`; socket opts are `MPTCP_INFO`, `MPTCP_TCPINFO`, `MPTCP_SUBFLOW_ADDRS`, `MPTCP_FULL_INFO`.
- Integration/risk/study notes: Several structs are size-negotiated/partially filled by kernel, so callers must zero and set size fields correctly; there are preserved holes and backward-compat alias macros, signaling ABI evolution constraints; study the size handshake pattern carefully.

## `sources/bpf-next/include/uapi/linux/mptcp_pm.h`
- Purpose: Auto-generated generic-netlink schema header for MPTCP path-manager commands, events, and nested attributes.
- Important symbols/deps: Defines family name/version plus enums for events (`mptcp_event_type`), PM commands, top-level attrs, endpoint attrs, subflow attrs, and event attrs.
- Integration/risk/study notes: Since it is generated from YAML, enum stability is part of the YNL contract; gaps in enum numbering are intentional and reflect historical ABI; study this as a netlink schema, not as executable logic.

## `sources/bpf-next/include/uapi/linux/mqueue.h`
- Purpose: POSIX message queue UAPI constants and `mq_attr` layout, plus Linux-specific notification cookie rules.
- Important symbols/deps: `MQ_PRIO_MAX`, `MQ_BYTES_MAX`, `struct mq_attr`, and `NOTIFY_*`/`NOTIFY_COOKIE_LEN`.
- Integration/risk/study notes: The SIGEV_THREAD note describes a user-space/netlink implementation detail that is easy to miss if only looking for constants; `mq_attr` uses `__kernel_long_t`, so ABI width varies by arch.

## `sources/bpf-next/include/uapi/linux/mroute.h`
- Purpose: IPv4 multicast routing UAPI: legacy setsockopt/ioctl commands, VIF/MFC control structs, counters, IGMP upcalls, and netlink table/vif/cache-report attributes.
- Important symbols/deps: Core structs are `vifctl`, `mfcctl`, `sioc_sg_req`, `sioc_vif_req`, and `igmpmsg`; commands span `MRT_INIT` through `MRT_FLUSH`; netlink attrs are `IPMRA_*`.
- Integration/risk/study notes: This header mixes old BSD-compatible socket control ABI with newer netlink schema; `vifbitmap_t` width and `MAXVIFS=32` are baked into userspace expectations; study control-plane paths separately from notification/report attributes.

## `sources/bpf-next/include/uapi/linux/mroute6.h`
- Purpose: IPv6 multicast routing counterpart to `mroute.h`, with MIF/MFC control, per-interface bitsets, and kernel-to-router messages over raw IPv6 sockets.
- Important symbols/deps: Defines `mif6ctl`, `mf6cctl`, `sioc_sg_req6`, `sioc_mif_req6`, `mrt6msg`, `if_set`, and `IP6MRA_CREPORT_*`.
- Integration/risk/study notes: Uses `sockaddr_in6`-based control structs and a payload-oriented `mrt6msg` designed to ride over raw IPv6 sockets after IPv6 headers are stripped; `IF_COPY`/`IF_ZERO` macros rely on `bcopy`/`bzero`, a legacy userspace assumption worth noting.

## `sources/bpf-next/include/uapi/linux/mrp_bridge.h`
- Purpose: Basic UAPI enums and constants for bridge Media Redundancy Protocol.
- Important symbols/deps: Frame sizing/version constants plus enums for ring roles/states, interconnect roles/states, port roles/states, and TLV/sub-TLV header types.
- Integration/risk/study notes: This is essentially a protocol vocabulary header; no structs are defined here, so integration happens through other netlink or bridge APIs that consume these enums.

## `sources/bpf-next/include/uapi/linux/msdos_fs.h`
- Purpose: FAT/MS-DOS filesystem on-disk layout and ioctl UAPI, covering boot sectors, FSINFO, short/long directory entries, and attribute/cluster constants.
- Important symbols/deps: Major structs are `fat_boot_sector`, `fat_boot_fsinfo`, `msdos_dir_entry`, `msdos_dir_slot`, and `__fat_dirent`; ioctls include `VFAT_IOCTL_READDIR_*` and `FAT_IOCTL_*`; many macros encode FAT12/16/32 EOF/bad/free cluster semantics.
- Integration/risk/study notes: This is raw disk-layout ABI with explicit little-endian fields and flexible unions for FAT16 vs FAT32 BPB extensions; many helper macros assume sector size and entry sizes; study long-name slot layout and FAT32 high-cluster handling closely.

## `sources/bpf-next/include/uapi/linux/msg.h`
- Purpose: SysV message queue UAPI: control commands, flags, queue metadata structs, and default limits.
- Important symbols/deps: `MSG_STAT`, `MSG_INFO`, `MSG_NOERROR`, `MSG_EXCEPT`, `MSG_COPY`; legacy `struct msqid_ds`, flexible `struct msgbuf`, `struct msginfo`, and included arch-specific `msqid64_ds` via `<asm/msgbuf.h>`.
- Integration/risk/study notes: This header explicitly preserves obsolete layout for compatibility, so multiple generations of ABI coexist; kernel pointer fields in old structs are unused placeholders for userspace but still layout-significant.

## `sources/bpf-next/include/uapi/linux/mshv.h`
- Purpose: Extensive UAPI for `/dev/mshv` and derived fds, exposing Microsoft Hyper-V partition, VP, VTL, interrupt, memory, and hypercall control surfaces.
- Important symbols/deps: Major ABIs include `mshv_create_partition{,_v2}`, `mshv_user_mem_region`, `mshv_user_irqfd`, `mshv_user_ioeventfd`, `mshv_root_hvcall`, `mshv_run_vp`, `mshv_get_set_vp_state`, plus many VTL/VMBus structs and IOCTLs grouped by fd type.
- Integration/risk/study notes: This is a complex ioctl ABI with strong alignment/MBZ requirements, flexible arrays, arch-conditional fields (`pt_disabled_xsave`), mmap offsets, and reused ioctl numbers across different fd types; study per-fd namespaces and required call ordering before trying to reason about behavior.

## `sources/bpf-next/include/uapi/linux/mtio.h`
- Purpose: Classic magnetic-tape ioctl UAPI for tape operations, status retrieval, and drive-option tuning.
- Important symbols/deps: `struct mtop`, `mtget`, `mtpos`; IOCTLs `MTIOCTOP`, `MTIOCGET`, `MTIOCPOS`; large constant sets for operations (`MTFSF`, `MTREW`, etc.), device types, status bits, and SCSI-tape option encoding.
- Integration/risk/study notes: Much of the ABI is legacy and hardware/driver-specific; `MTSETDRVBUFFER` multiplexes multiple option spaces through bitfields in one integer, so caller-side encoding is easy to get wrong.

## `sources/bpf-next/include/uapi/linux/nbd-netlink.h`
- Purpose: Generic-netlink schema for configuring and monitoring Network Block Device instances.
- Important symbols/deps: Defines family name/version/mcast group; top-level attrs like `NBD_ATTR_INDEX`, `NBD_ATTR_SOCKETS`, `NBD_ATTR_DEVICE_LIST`; nested schemas for device and socket lists; commands `NBD_CMD_CONNECT`, `DISCONNECT`, `RECONFIGURE`, `STATUS`.
- Integration/risk/study notes: This is the structured replacement/complement for legacy ioctl-based NBD management; understanding nesting is the main study task, especially repeated `*_ITEM` containers.

## `sources/bpf-next/include/uapi/linux/nbd.h`
- Purpose: Legacy ioctl and wire-format UAPI for Network Block Device setup and request/reply exchange.
- Important symbols/deps: Device ioctls `NBD_SET_SOCK` through `NBD_SET_FLAGS`; protocol opcodes `NBD_CMD_*`; server/client flags; packed network structs `nbd_request` and `nbd_reply` using big-endian fields and cookie/handle union.
- Integration/risk/study notes: This header spans both local control-plane ioctls and on-the-wire packet layout, so endian handling is central; newer userspace prefers cookies over `handle`, but the union preserves compatibility.

## `sources/bpf-next/include/uapi/linux/ncsi.h`
- Purpose: Netlink command and attribute schema for NCSI package/channel discovery and control on network devices.
- Important symbols/deps: Commands like `NCSI_CMD_PKG_INFO`, `SET_INTERFACE`, `SEND_CMD`, `SET_PACKAGE_MASK`, `SET_CHANNEL_MASK`; top-level attrs `NCSI_ATTR_*`; nested package/channel attr enums.
- Integration/risk/study notes: This is a schema header with rich comment-level documentation of required attrs per command; study nested package/channel list organization and mask-setting commands for control-plane tooling.

## `sources/bpf-next/include/uapi/linux/ndctl.h`
- Purpose: UAPI for NVDIMM/ND control ioctls, including config-data access, vendor pass-through, address-range scrub, clear-error, and command packaging helpers.
- Important symbols/deps: Many packed command structs (`nd_cmd_*`), ioctl definitions on base `'N'`, device-type IDs, driver flags, family IDs, and helper inline functions `nvdimm_bus_cmd_name()` / `nvdimm_cmd_name()`.
- Integration/risk/study notes: Flexible-array payload wrappers and packed structs make this strongly ABI-sensitive; the inline name helpers are unusual in UAPI and useful for tooling but not authoritative for command validation; study bus-level vs DIMM-level command numbering carefully because some values overlap by namespace.

## `sources/bpf-next/include/uapi/linux/neighbour.h`
- Purpose: UAPI for neighbor/ARP/FDB netlink messages, neighbor table configuration, cache info, and FDB extended attributes.
- Important symbols/deps: Core structs are `ndmsg`, `nda_cacheinfo`, `ndt_stats`, `ndtmsg`, `ndt_config`; attrs span `NDA_*`, `NDTA_*`, `NDTPA_*`, `NFEA_*`; flags/states include `NTF_*`, `NUD_*`.
- Integration/risk/study notes: This header mixes per-entry neighbor messages with table-configuration messages; many flags have nuanced lifetime semantics documented in comments, especially for bridge FDB entries and managed/external entries; study message family/context before interpreting an attr set.

## `sources/bpf-next/include/uapi/linux/net.h`
- Purpose: Core socket-syscall numbering and socket-state enum for the generic Linux networking layer.
- Important symbols/deps: Includes `linux/socket.h` and `asm/socket.h`; defines `SYS_SOCKET` through `SYS_SENDMMSG`, `NPROTO`, `socket_state`, and `__SO_ACCEPTCON`.
- Integration/risk/study notes: Mostly historical/ABI glue; syscall-number constants are not the same thing as arch syscall table numbers, but internal dispatch identifiers used in some interfaces.

## `sources/bpf-next/include/uapi/linux/net_dropmon.h`
- Purpose: Drop monitor netlink UAPI for configuring drop alerts and receiving packet-drop summaries or per-packet reports.
- Important symbols/deps: Message payloads `net_dm_config_msg`, `net_dm_alert_msg`, `net_dm_user_msg`; commands `NET_DM_CMD_*`; attrs `NET_DM_ATTR_*`; alert mode enum and nested port/stats attrs.
- Integration/risk/study notes: Two styles of ABI coexist: old fixed structs and newer attribute-based netlink messages; `net_dm_drop_point.pc[8]` stores a raw program counter footprint, so consumers need external symbolization.

## `sources/bpf-next/include/uapi/linux/net_namespace.h`
- Purpose: Attribute IDs for `RTM_NEWNSID`/`RTM_GETNSID` network-namespace identification messages.
- Important symbols/deps: `NETNSA_*` attrs and sentinel `NETNSA_NSID_NOT_ASSIGNED`.
- Integration/risk/study notes: Minimal netlink schema header; main study point is distinguishing current/target namespace IDs and pid/fd-based lookup inputs.

## `sources/bpf-next/include/uapi/linux/net_shaper.h`
- Purpose: Auto-generated netlink schema for configuring generic network shapers and querying capabilities.
- Important symbols/deps: Family name/version; enums for shaper scope, metric, attrs for handles and capabilities, and commands `GET`, `SET`, `DELETE`, `GROUP`, `CAP_GET`.
- Integration/risk/study notes: This is schema-first UAPI with nested handle attrs (`scope`, `id`); `NET_SHAPER_SCOPE_NODE` hints at hierarchical scheduling trees, so parent/leaf semantics are important despite the lack of structs.

## `sources/bpf-next/include/uapi/linux/net_tstamp.h`
- Purpose: UAPI for network packet timestamping and transmit-time scheduling.
- Important symbols/deps: `SOF_TIMESTAMPING_*` flags and masks, `struct so_timestamping`, `struct hwtstamp_config`, enums for provider qualifier, hwtstamp flags, TX types, RX filters, `struct scm_ts_pktinfo`, `struct sock_txtime`, and `txtime_flags`.
- Integration/risk/study notes: Several flag spaces overlap conceptually but target different APIs (socket option, SIOCSHWTSTAMP, SCM cmsg, SO_TXTIME); comments are essential for understanding which flags request recording versus reporting; study mask macros and feature subsets such as `SOF_TIMESTAMPING_TX_RECORD_MASK`.

## `sources/bpf-next/include/uapi/linux/netconf.h`
- Purpose: Netlink UAPI for per-interface/default network configuration queries and updates.
- Important symbols/deps: `struct netconfmsg`, `NETCONFA_*` attrs, and special ifindex selectors `NETCONFA_IFINDEX_ALL` / `DEFAULT`.
- Integration/risk/study notes: Compact schema header; the main risk is misinterpreting special negative ifindex values that switch between “all” and “default” scopes.

## `sources/bpf-next/include/uapi/linux/netdev.h`
- Purpose: Auto-generated generic-netlink schema for modern netdev management and introspection: XDP features, page pools, NAPI, queues, qstats, DMABUF, leases, and queue creation/binding.
- Important symbols/deps: Family name/version plus many enum-only schemas: XDP feature bitmasks, XSK flags, queue types, NAPI threading state, and attr sets like `NETDEV_A_DEV_*`, `NETDEV_A_PAGE_POOL_*`, `NETDEV_A_QUEUE_*`, `NETDEV_A_QSTATS_*`, with commands `NETDEV_CMD_*`.
- Integration/risk/study notes: This header is large but purely declarative; understanding nesting and attribute namespaces is more important than memorizing values; generated origin implies consumers should track YAML spec changes for ABI evolution.

## `sources/bpf-next/include/uapi/linux/netdevice.h`
- Purpose: Small public header for generic network-device constants layered on top of `if.h`/`if_link.h`/Ethernet headers.
- Important symbols/deps: `MAX_ADDR_LEN`, `INIT_NETDEV_GROUP`, interface name assignment types (`NET_NAME_*`), media port enum values (`IF_PORT_*`), and hardware address assignment types (`NET_ADDR_*`).
- Integration/risk/study notes: This is mostly shared vocabulary used by other netdev interfaces; constants are simple, but they classify device identity/origin in sysfs and rtnetlink-visible contexts.

## `sources/bpf-next/include/uapi/linux/netfilter.h`
- Purpose: Core Netfilter userspace ABI for hook verdicts, verdict encoding, hook numbers, protocol families, and generic IPv4/IPv6 address union.
- Important symbols/deps: Verdict constants `NF_DROP`..`NF_STOP`, encoding helpers `NF_QUEUE_NR()` and `NF_DROP_ERR()`, hook enums `nf_inet_hooks`/`nf_dev_hooks`, protocol family enum `NFPROTO_*`, and `union nf_inet_addr`.
- Integration/risk/study notes: Verdict values overload high bits with queue or errno payloads, which is central to many user/kernel interfaces; `NFPROTO_DECNET` is preserved only for userspace compatibility.

## `sources/bpf-next/include/uapi/linux/netfilter/ipset/ip_set.h`
- Purpose: Main ipset userspace ABI: protocol versioning, command/attribute enums, error codes, flag spaces, set identifiers, and legacy `SO_IP_SET` ioctl request structs.
- Important symbols/deps: Defines `IPSET_PROTOCOL`, `IPSET_MAXNAMELEN`, `enum ipset_cmd`, command attrs, CADT/ADT attrs, error enums, command/CADT/create flags, `ip_set_id_t`, counter-match structs, and socket-op request wrappers.
- Integration/risk/study notes: This is a dense netlink schema with overlapping attribute spaces for create/add/del/test operations; study command-level vs element-level flags carefully, since bit positions are reused in different namespaces.

## `sources/bpf-next/include/uapi/linux/netfilter/ipset/ip_set_bitmap.h`
- Purpose: Bitmap-type-specific ipset error codes.
- Important symbols/deps: Extends `IPSET_ERR_TYPE_SPECIFIC` with `IPSET_ERR_BITMAP_RANGE` and `IPSET_ERR_BITMAP_RANGE_SIZE`; depends on `ip_set.h`.
- Integration/risk/study notes: Small extension header; relevant when mapping kernel netlink errors back to set-type semantics.

## `sources/bpf-next/include/uapi/linux/netfilter/ipset/ip_set_hash.h`
- Purpose: Hash-type-specific ipset error codes.
- Important symbols/deps: Adds `IPSET_ERR_HASH_FULL`, `IPSET_ERR_HASH_ELEM`, protocol/range-related hash errors; depends on `ip_set.h`.
- Integration/risk/study notes: Like the bitmap variant, this is mainly for error decoding in userland tooling.

## `sources/bpf-next/include/uapi/linux/netfilter/ipset/ip_set_list.h`
- Purpose: List-type-specific ipset error codes.
- Important symbols/deps: Defines reference/set-loop/list-full style errors such as `IPSET_ERR_NAME`, `IPSET_ERR_LOOP`, `IPSET_ERR_LIST_FULL`; depends on `ip_set.h`.
- Integration/risk/study notes: Another narrow error-extension header; useful when interpreting list:set behavior and dependency constraints.

## `sources/bpf-next/include/uapi/linux/netfilter/nf_conntrack_common.h`
- Purpose: Shared conntrack UAPI for connection states, status bits, events, and expectation flags.
- Important symbols/deps: `enum ip_conntrack_info`, state-bit macros `NF_CT_STATE_*`, `enum ip_conntrack_status`, event enums, and expectation flags.
- Integration/risk/study notes: Userspace and kernel share many statuses, but some values differ under `__KERNEL__`; comments around immutable bits and offload/template semantics are important for tooling that inspects conntrack state.

## `sources/bpf-next/include/uapi/linux/netfilter/nf_conntrack_ftp.h`
- Purpose: Exposes FTP helper/parser event types to userspace.
- Important symbols/deps: `enum nf_ct_ftp_type` with `PORT`, `PASV`, `EPRT`, `EPSV`.
- Integration/risk/study notes: Tiny helper-specific vocabulary header; its value is mainly in ctnetlink or helper configuration interoperability.

## `sources/bpf-next/include/uapi/linux/netfilter/nf_conntrack_sctp.h`
- Purpose: Exposes SCTP conntrack state machine values.
- Important symbols/deps: Includes tuple-common header; defines `enum sctp_conntrack` from `NONE` to shutdown/heartbeat states and `MAX`.
- Integration/risk/study notes: State names mirror SCTP handshake/lifecycle, but one value is marked “no longer used”; userspace consumers should not assume every enum state is actively emitted.

## `sources/bpf-next/include/uapi/linux/netfilter/nf_conntrack_tcp.h`
- Purpose: Exposes TCP conntrack states and per-direction TCP feature/state flags.
- Important symbols/deps: `enum tcp_conntrack`, flag macros like `IP_CT_TCP_FLAG_WINDOW_SCALE`, `...SACK_PERM`, `...DATA_UNACKNOWLEDGED`, and `struct nf_ct_tcp_flags`.
- Integration/risk/study notes: Contains both externally visible states and internal-ish timeout-related sentinel values; `TCP_CONNTRACK_LISTEN` is obsolete and aliased to `SYN_SENT2`, showing ABI preservation pressure.

## `sources/bpf-next/include/uapi/linux/netfilter/nf_conntrack_tuple_common.h`
- Purpose: Shared tuple-direction and manipulable protocol-part definitions used by conntrack/NAT UAPIs.
- Important symbols/deps: `enum ip_conntrack_dir`, `union nf_conntrack_man_proto`, and `CTINFO2DIR(ctinfo)`; pulls in netfilter and conntrack-common definitions.
- Integration/risk/study notes: This is a foundational type header reused by NAT and helper APIs; all fields are in network order, which matters for userland marshalling.

## `sources/bpf-next/include/uapi/linux/netfilter/nf_log.h`
- Purpose: Netfilter logging option flags and prefix-size limit.
- Important symbols/deps: `NF_LOG_TCPSEQ`, `NF_LOG_TCPOPT`, `NF_LOG_IPOPT`, `NF_LOG_UID`, `NF_LOG_MACDECODE`, `NF_LOG_MASK`, `NF_LOG_PREFIXLEN`.
- Integration/risk/study notes: Small but important for xt_LOG/NFLOG-adjacent configuration; `NF_LOG_NFLOG` is reserved/unsupported and explicitly should not be reused.

## `sources/bpf-next/include/uapi/linux/netfilter/nf_nat.h`
- Purpose: Userspace NAT range/type definitions shared by netfilter NAT configuration paths.
- Important symbols/deps: Range flag macros `NF_NAT_RANGE_*`, IPv4-only compat structs `nf_nat_ipv4_range` / `nf_nat_ipv4_multi_range_compat`, generic `nf_nat_range`, and extended `nf_nat_range2`.
- Integration/risk/study notes: This header shows ABI evolution from IPv4-only to family-agnostic address unions and later `base_proto` support; callers must pick the correct range struct for the interface they target.

## `sources/bpf-next/include/uapi/linux/netfilter/nf_synproxy.h`
- Purpose: SYNPROXY option bits and compact configuration struct.
- Important symbols/deps: `NF_SYNPROXY_OPT_*`, mask macro, and `struct nf_synproxy_info` containing option bits, window scale, and MSS.
- Integration/risk/study notes: Small protocol-tuning ABI; note that `NF_SYNPROXY_OPT_ECN` exists but is not included in `NF_SYNPROXY_OPT_MASK`, which is an intentional detail worth checking in consumers.
