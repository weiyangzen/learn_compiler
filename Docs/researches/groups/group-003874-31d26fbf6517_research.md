## `sources/bpf-next/include/uapi/linux/kvm.h`
- Purpose: primary UAPI for `/dev/kvm`; defines stable ABI for VM/vCPU/device creation, capability probing, memory registration, exits, register access, IRQ routing, stats, and newer confidential-compute or guest-memfd flows.
- Important symbols: `KVM_API_VERSION`, `struct kvm_userspace_memory_region{,2}`, `struct kvm_run`, the `KVM_EXIT_*` enum space, `KVM_CAP_*`, `KVM_REG_*` encoding, `KVM_SET_*`/`KVM_GET_*`/`KVM_CREATE_*` ioctls, dirty-ring types, binary stats types, `kvm_memory_attributes`, `kvm_create_guest_memfd`.
- Dependencies/configuration: pulls generic UAPI headers plus `asm/kvm.h`; many fields/unions are architecture-gated (`__KVM_S390`, `__KVM_HAVE_PIT`, `kvm_sync_regs`, arch debug structs), so layout understanding requires the arch header too.
- Integration role: this is the contract consumed by VMMs such as QEMU/firecracker-style runtimes; almost every KVM interaction starts with `KVM_CHECK_EXTENSION`, then uses the structs and ioctls declared here.
- Risks: extremely ABI-sensitive header with many packed/size-fixed unions and forward-reserved padding; `struct kvm_run` is mmap-shared and TOCTOU-sensitive, reflected by `HINT_UNSAFE_IN_KVM`; userspace must branch on `KVM_CAP_*` before using newer fields like memory attributes, guest_memfd, dirty rings, or stats FDs.
- Study notes: map the header in layers: VM memory model, exit model (`kvm_run`), per-vCPU register APIs, irqchip/device model, then newer features like TDX/SNP/Xen/Hyper-V/statistics. The comments around `emulation_failure`, dirty rings, and stats descriptors are the highest-value ABI commentary.

## `sources/bpf-next/include/uapi/linux/kvm_para.h`
- Purpose: paravirtual guest-side hypercall/feature header for KVM guests, not the `/dev/kvm` management ABI.
- Important symbols: `KVM_ENOSYS`/`KVM_EFAULT`-style return codes and hypercall numbers `KVM_HC_*` such as `FEATURES`, `KICK_CPU`, `CLOCK_PAIRING`, `SEND_IPI`, `MAP_GPA_RANGE`.
- Dependencies/configuration: delegates architecture-specific calling convention and feature discovery to `asm/kvm_para.h`.
- Integration role: used by guest kernels/libc-side low-level code to issue KVM hypercalls in an arch-correct way.
- Risks: the numeric hypercall IDs are generic, but actual invocation and availability are arch-specific; callers must not assume presence without `kvm_para_available` / arch feature checks.
- Study notes: read this together with the matching `asm/kvm_para.h`; this file is the cross-arch number registry, not the implementation detail.

## `sources/bpf-next/include/uapi/linux/l2tp.h`
- Purpose: UAPI for L2TP-over-IP sockets plus generic-netlink control of L2TP tunnels and sessions.
- Important symbols: `sockaddr_l2tpip`, `sockaddr_l2tpip6`, netlink commands `L2TP_CMD_*`, attributes `L2TP_ATTR_*`, nested stats attrs, and enums for pseudowire type, encapsulation, L2-specific sublayer, sequencing, and debug flags.
- Dependencies/configuration: depends on socket/IPv4/IPv6 UAPIs; netlink userspace must interpret attribute types exactly as documented in comments.
- Integration role: supports both socket address binding for L2TPv3 over IP and control-plane creation/deletion/query of tunnels/sessions via generic netlink family `"l2tp"`.
- Risks: many attrs are explicitly marked unused; userspace should not rely on them becoming functional. Several fields are variable-type TLVs, so type/length validation matters.
- Study notes: the comments above `L2TP_CMD_*` are effectively the command schema; they are the quickest way to map which attrs belong to which operation.

## `sources/bpf-next/include/uapi/linux/landlock.h`
- Purpose: userspace ABI for Landlock sandboxing: ruleset creation, rule addition, and self-restriction semantics.
- Important symbols: `struct landlock_ruleset_attr`, `LANDLOCK_CREATE_RULESET_*`, `LANDLOCK_RESTRICT_SELF_*`, `enum landlock_rule_type`, `landlock_path_beneath_attr`, `landlock_net_port_attr`, filesystem access bits `LANDLOCK_ACCESS_FS_*`, network bits `LANDLOCK_ACCESS_NET_*`, scope bits `LANDLOCK_SCOPE_*`.
- Dependencies/configuration: only depends on fixed-width types, but the ABI is versioned semantically through syscall flags and the documented “since ABI version N” comments.
- Integration role: policy-building userspace uses these bitmasks and structs with the Landlock syscalls to build per-process file/network/IPC confinement.
- Risks: semantics are intentionally subtle. `LANDLOCK_ACCESS_FS_REFER` is denied by default for historical reasons; several rights exist only from later ABI versions; some syscall families remain intentionally unrestricted. Logging flags also affect audit noise and cross-thread behavior.
- Study notes: the large comments are part of the spec, especially for reparenting, logging, and scope behavior. Treat them as normative when interpreting access-denied outcomes like `EACCES` vs `EXDEV`.

## `sources/bpf-next/include/uapi/linux/libc-compat.h`
- Purpose: coordination layer preventing duplicate/conflicting definitions between Linux UAPI headers and libc headers.
- Important symbols: the `__UAPI_DEF_*` guard macros for `if.h`, `in.h`, `in6.h`, and `xattr.h`.
- Dependencies/configuration: branches primarily on `__GLIBC__` and glibc include guards such as `_NET_IF_H`, `_NETINET_IN_H`, `_SYS_XATTR_H`; non-glibc libcs can predefine the same macros to opt out.
- Integration role: included early by conflict-prone UAPI headers so they can conditionally emit types/constants only when libc has not already done so.
- Risks: this is inclusion-order sensitive by design. If a libc does not participate correctly, duplicate definitions or ABI drift can still occur.
- Study notes: the long prologue explains the intended handshake. This file is policy, not just macros: first-inclusion order determines which side suppresses definitions.

## `sources/bpf-next/include/uapi/linux/limits.h`
- Purpose: exports a small set of kernel UAPI path/name/xattr/process-size limits.
- Important symbols: `NR_OPEN`, `NGROUPS_MAX`, `ARG_MAX`, `NAME_MAX`, `PATH_MAX`, `PIPE_BUF`, and xattr size/name/list limits.
- Dependencies/configuration: standalone constants only.
- Integration role: consumed by userspace needing kernel-aligned compile-time limits without libc-specific wrappers.
- Risks: these are UAPI constants, not universal runtime truths for all filesystems or libc environments; code should not over-assume portability from them alone.
- Study notes: simple header; main relevance is when auditing hard-coded buffer sizing or syscall argument expectations.

## `sources/bpf-next/include/uapi/linux/lirc.h`
- Purpose: UAPI for Linux infrared remote-control devices, modes, events, protocol IDs, and driver ioctls.
- Important symbols: MODE2 encodings (`LIRC_MODE2_*`, `LIRC_SPACE/PULSE/...`), capability flags `LIRC_CAN_*`, ioctls `LIRC_GET_*` / `LIRC_SET_*`, `struct lirc_scancode`, `enum rc_proto`.
- Dependencies/configuration: depends on `linux/ioctl.h` and fixed-width types; userspace reads/writes either raw pulse timing words or structured scancodes depending on mode.
- Integration role: supports infrared receive/transmit configuration and decoded scancode I/O for `lircd`-style stacks.
- Risks: several capability flags are legacy no-ops kept only for build compatibility; `lirc_t` is just `int`, so code relying on a different width would be wrong.
- Study notes: separate the API into three parts: raw timing word format, capability negotiation, and structured scancode/protocol mode.

## `sources/bpf-next/include/uapi/linux/liveupdate.h`
- Purpose: ioctl ABI for `/dev/liveupdate`, exposing session-oriented preservation/restoration of kernel-backed resources across live kernel update.
- Important symbols: ioctl type `LIVEUPDATE_IOCTL_TYPE`, session-name sizing, session/device command enums, structs for `create_session`, `retrieve_session`, `preserve_fd`, `retrieve_fd`, `finish`, and matching ioctl macros.
- Dependencies/configuration: uses a uniform extensible-struct convention: first field is `size`, unknown tail bytes must be zero, and errno meanings are standardized in the header comments.
- Integration role: a userspace orchestrator creates/names sessions before update, asks the kernel to preserve selected FDs by opaque token, then reattaches/restores them after booting into the new kernel.
- Risks: very new ABI and highly stateful. Correct sequencing matters: preserve before update, retrieve session after update, retrieve preserved FDs before `FINISH`. The docs mention supported FD classes but actual support is kernel-dependent.
- Study notes: the top “General ioctl format” comment is essential: it defines forward-compat rules and expected errno interpretation for the entire ABI.

## `sources/bpf-next/include/uapi/linux/llc.h`
- Purpose: UAPI for IEEE 802.2 LLC sockets.
- Important symbols: `struct sockaddr_llc`, LLC socket options `enum llc_sockopts`, SAP constants `LLC_SAP_*`, and ancillary `struct llc_pktinfo`.
- Dependencies/configuration: depends on `linux/socket.h` and `linux/if.h` for address-family types and `IFHWADDRLEN`.
- Integration role: lets userspace address LLC peers, configure retransmit/timer/window behavior, and exchange ancillary packet metadata.
- Risks: niche protocol surface with many hard-coded maxima; callers must observe exact sockaddr layout/padding for compatibility.
- Study notes: the `sockaddr_llc` shape is the main ABI object; the rest is mostly option numbering and SAP constants.

## `sources/bpf-next/include/uapi/linux/loadpin.h`
- Purpose: one-ioctl UAPI for configuring LoadPin trusted dm-verity root digests through securityfs.
- Important symbols: `LOADPIN_IOC_MAGIC`, `LOADPIN_IOC_SET_TRUSTED_VERITY_DIGESTS`.
- Dependencies/configuration: expects the ioctl to be issued against the `securityfs` file `loadpin/dm-verity`; payload is a file descriptor from which ASCII digest lines are read.
- Integration role: enables a userspace policy manager to seed the set of verity roots LoadPin should trust.
- Risks: interface is extremely narrow and tied to securityfs object placement and text-file formatting; misuse is more likely operational than structural.
- Study notes: the comment fully defines the contract; there are no helper structs, so the only thing to track is ioctl target and fd content format.

## `sources/bpf-next/include/uapi/linux/lockd_netlink.h`
- Purpose: auto-generated generic-netlink family definition for configuring/querying `lockd`.
- Important symbols: family metadata `LOCKD_FAMILY_NAME`, `LOCKD_FAMILY_VERSION`, server attrs `LOCKD_A_SERVER_*`, commands `LOCKD_CMD_SERVER_SET/GET`.
- Dependencies/configuration: generated from `Documentation/netlink/specs/lockd.yaml`; intended to match YNL/netlink tooling.
- Integration role: gives userspace a schema for lockd server grace time and port configuration/query operations.
- Risks: minimal header; actual attr types and policy live in the YAML/kernel implementation, so this alone is not enough for full client validation.
- Study notes: because it is generated, treat naming and numbering as mechanically derived ABI, not handwritten documentation.

## `sources/bpf-next/include/uapi/linux/loop.h`
- Purpose: UAPI for loop block devices and `/dev/loop-control`.
- Important symbols: `LO_FLAGS_*`, `struct loop_info`, `struct loop_info64`, `struct loop_config`, encryption type constants, `LOOP_SET_*`/`GET_*`/`CTL_*` ioctl numbers.
- Dependencies/configuration: includes legacy `__kernel_old_dev_t` and modern fixed-width types; old and 64-bit status structs are both retained for compatibility.
- Integration role: supports attaching backing files, configuring offsets/size limits/flags/block size, and atomically setting up a loop device through `LOOP_CONFIGURE`.
- Risks: mixed legacy/modern ABI. `loop_info` has obsolete encryption fields that are kept but ignored; settable vs clearable flag masks differ by ioctl path, so userspace must not assume every flag is mutable everywhere.
- Study notes: modern code should prefer `loop_info64` and `LOOP_CONFIGURE`; the older numeric ioctls remain relevant mostly for compatibility audits.

## `sources/bpf-next/include/uapi/linux/lp.h`
- Purpose: legacy parallel-printer UAPI: status bits, default timing constants, and printer ioctls.
- Important symbols: status flags `LP_*`, 8255 status bits `LP_P*`, defaults `LP_INIT_*`, ioctls such as `LPCHAR`, `LPTIME`, `LPRESET`, `LPGETSTATUS`, and the time64-sensitive `LPSETTIMEOUT`.
- Dependencies/configuration: depends on `__BITS_PER_LONG`, `time_t`, and `__kernel_long_t` to choose old vs new timeout ioctl encoding on 32-bit platforms.
- Integration role: lets userspace tune printer timeout/IRQ/abort behavior and query/reset the device.
- Risks: old ABI with compatibility complexity. `LPSETTIMEOUT` is a macro selecting between encodings based on userspace type sizes, so cross-abi tooling must be careful.
- Study notes: the compatibility switch for timeout is the interesting part; much of the rest is historical hardware control surface.

## `sources/bpf-next/include/uapi/linux/lsm.h`
- Purpose: generic userspace API building block for Linux Security Modules to exchange or query security contexts/attributes.
- Important symbols: `struct lsm_ctx`, `LSM_ID_*`, `LSM_ATTR_*`, `LSM_FLAG_SINGLE`.
- Dependencies/configuration: uses flexible-array member with `__counted_by(ctx_len)` and relies on `linux/unistd.h`/type headers for syscall-facing layout.
- Integration role: provides a common typed envelope so multiple LSMs can expose context-like values without each inventing a separate struct format.
- Risks: `ctx` interpretation is LSM-specific and may be string or binary; callers must honor `len`/`ctx_len` exactly and zero flags unless the targeted LSM defines them.
- Study notes: understand this as an extensible carrier format plus global ID registry, not as a policy language.

## `sources/bpf-next/include/uapi/linux/lwtunnel.h`
- Purpose: enumerates netlink attribute namespaces for lightweight tunnel encapsulation types and per-encap option families.
- Important symbols: `enum lwtunnel_encap_types`, `lwtunnel_ip_t`, `lwtunnel_ip6_t`, IP option sub-namespaces (Geneve/VXLAN/ERSPAN), BPF tunnel attrs, XFRM attrs, `LWT_BPF_MAX_HEADROOM`.
- Dependencies/configuration: standalone type/enum header used by rtnetlink-facing networking APIs.
- Integration role: userspace routing stacks encode nested netlink attributes for LWT encapsulation using these numeric IDs.
- Risks: this is only the ID catalog; correct payload shape must come from kernel docs/implementation. Adding new enums is ABI additive, so old userspace must probe/handle unknown attrs gracefully.
- Study notes: easiest mental model is “attr keyspace for lwtunnel rtnetlink messages,” grouped by encapsulation family.

## `sources/bpf-next/include/uapi/linux/magic.h`
- Purpose: exports filesystem and kernel-object magic numbers, typically used with `statfs()`/superblock identification.
- Important symbols: `*_SUPER_MAGIC` constants for many filesystems plus other magic values like `BPF_FS_MAGIC`, `ANON_INODE_FS_MAGIC`, `DMA_BUF_MAGIC`, `GUEST_MEMFD_MAGIC`.
- Dependencies/configuration: standalone constants.
- Integration role: lets userspace identify mount/object types without parsing strings.
- Risks: purely identification constants; some values intentionally alias related filesystems (`EXT2/3/4` share `0xEF53`), so higher-level differentiation may require more than magic numbers.
- Study notes: useful for audits involving filesystem-type checks or sandbox policies keyed on `statfs().f_type`.

## `sources/bpf-next/include/uapi/linux/major.h`
- Purpose: registry of classic major device numbers for block/char devices.
- Important symbols: the many `*_MAJOR` constants such as `MEM_MAJOR`, `TTY_MAJOR`, `LP_MAJOR`, `LOOP_MAJOR`, `MISC_MAJOR`, `USB_CHAR_MAJOR`, `BLOCK_EXT_MAJOR`.
- Dependencies/configuration: standalone constants with a doc pointer to `Documentation/admin-guide/devices.rst`.
- Integration role: enables userspace and low-level tooling to interpret or construct `dev_t`-related policy/configuration using stable major numbers.
- Risks: many values are historical and architecture/subsystem specific; modern dynamic device management often makes direct use less central.
- Study notes: best treated as a compatibility table, not as discovery logic.

## `sources/bpf-next/include/uapi/linux/map_benchmark.h`
- Purpose: ioctl ABI for a DMA mapping/unmapping benchmark facility.
- Important symbols: `DMA_MAP_BENCHMARK`, max bounds (`DMA_MAP_MAX_THREADS`, `DMA_MAP_MAX_SECONDS`, `DMA_MAP_MAX_TRANS_DELAY`), DMA direction constants, benchmark mode enum, `struct map_benchmark`.
- Dependencies/configuration: depends on timing constants like `NSEC_PER_MSEC` being visible from included kernel headers in broader builds; the struct has reserved expansion space for ABI growth.
- Integration role: userspace submits benchmark parameters and receives aggregate latency stats for DMA map/unmap behavior.
- Risks: parameter bounds matter; callers must keep future-reserved `expansion` bytes sane, and mode-specific interpretation of `granule` is easy to misuse.
- Study notes: `struct map_benchmark` is both request and response; distinguish input knobs from output statistics.

## `sources/bpf-next/include/uapi/linux/map_to_14segment.h`
- Purpose: helper UAPI/header-library for mapping ASCII characters to 14-segment display bit patterns.
- Important symbols: segment bit indices `BIT_SEG14_*`, `struct seg14_conversion_map`, `map_to_seg14()`, `SEG14_CONVERSION_MAP`, `SEG14_DEFAULT_MAP`, and the large macro-built ASCII table.
- Dependencies/configuration: relies on byte-order helpers and stores entries as big-endian `__be16`; returns `-EINVAL` for out-of-range characters.
- Integration role: intended for device drivers and optionally sysfs-exposed user-customizable character maps for segmented displays.
- Risks: the `_SEG14` macro parameter naming is non-obvious, and endian conversion matters because the table is stored in big-endian form.
- Study notes: treat this like a small header-only utility with a default lookup table, not a syscall ABI. The sysfs example in comments shows intended integration pattern.

## `sources/bpf-next/include/uapi/linux/map_to_7segment.h`
- Purpose: 7-segment analogue of the previous header: ASCII-to-segment lookup utilities and default maps.
- Important symbols: `BIT_SEG7_*`, `struct seg7_conversion_map`, `map_to_seg7()`, `SEG7_CONVERSION_MAP`, `SEG7_DEFAULT_MAP`, `MAP_ASCII7SEG_ALPHANUM`, `MAP_ASCII7SEG_ALPHANUM_LC`.
- Dependencies/configuration: lightweight header needing only `linux/errno.h`.
- Integration role: used by display drivers or user-customizable sysfs mappings for seven-segment devices.
- Risks: purely table-driven and lossy by nature; many symbols/letters are only approximated on 7 segments. Out-of-range chars return `-EINVAL`.
- Study notes: unlike the 14-segment variant, this table stores host-endian bytes directly and is simpler to consume.

## `sources/bpf-next/include/uapi/linux/matroxfb.h`
- Purpose: framebuffer/V4L2-adjacent ioctl definitions for Matrox framebuffer output routing and mode control.
- Important symbols: `struct matroxioc_output_mode`, output selectors `MATROXFB_OUTPUT_*`, mode selectors `MATROXFB_OUTPUT_MODE_*`, connection bitmasks, `MATROXFB_SET/GET_*` ioctls, `enum matroxfb_ctrl_id`.
- Dependencies/configuration: depends on V4L2 and framebuffer headers; ioctl macros oddly use `size_t` as the payload type marker, not the concrete struct type.
- Integration role: allows userspace to switch TV/monitor/DFP outputs and query routing/capabilities on Matrox hardware.
- Risks: legacy, driver-specific ABI. The use of `size_t` in ioctl encodings means code must rely on driver expectations rather than inferring from macro spelling.
- Study notes: most important split is between output mode selection and output-connection bitmasks.

## `sources/bpf-next/include/uapi/linux/max2175.h`
- Purpose: tiny V4L2 control-ID extension header for the MAX2175 tuner.
- Important symbols: `V4L2_CID_MAX2175_I2S_ENABLE`, `..._HSLS`, `..._RX_MODE`.
- Dependencies/configuration: depends on `linux/v4l2-controls.h` and its `V4L2_CID_USER_MAX217X_BASE`.
- Integration role: gives userspace stable control IDs to use with standard V4L2 control ioctls.
- Risks: no payload semantics are documented here; meaning/ranges must come from driver or broader V4L2 docs.
- Study notes: essentially an ID registry, not a full API spec.

## `sources/bpf-next/include/uapi/linux/mctp.h`
- Purpose: socket and ioctl UAPI for Management Component Transport Protocol.
- Important symbols: `mctp_eid_t`, `struct mctp_addr`, `sockaddr_mctp`, `sockaddr_mctp_ext`, `mctp_fq_addr`, network/address constants, tag bits (`MCTP_TAG_*`), socket option `MCTP_OPT_ADDR_EXT`, tag-allocation ioctls and their control structs.
- Dependencies/configuration: depends on socket and netdevice headers for address-family types and `MAX_ADDR_LEN`.
- Integration role: supports MCTP datagram addressing and kernel-managed tag allocation/release, including multi-network-aware `*_TAG2` ioctls.
- Risks: old `mctp_ioc_tag_ctl` is explicitly deprecated because it assumes a default network; multi-network systems should use `mctp_ioc_tag_ctl2`. Tag ownership/preallocation bits must be preserved correctly.
- Study notes: focus on three concepts: routable EIDs plus local network ID, socket addressing, and kernel allocation lifecycle for message tags.

## `sources/bpf-next/include/uapi/linux/mdio.h`
- Purpose: large constant/bitfield registry for MDIO clause 22/45 PHY management, including registers, device IDs, speed/type fields, EEE, BASE-T1, LASI, and USXGMII status.
- Important symbols: `MDIO_MMD_*`, generic register numbers (`MDIO_CTRL1`, `MDIO_STAT1`, etc.), huge sets of capability/status bit masks, `MDIO_PHY_ID_*`, and helper `mdio_phy_id_c45()`.
- Dependencies/configuration: builds on `linux/mii.h`; many macros reuse MII-layer constants such as `BMCR_*`, `BMSR_*`, `ADVERTISE_*`, `LPA_*`, `GENMASK`, `BIT`.
- Integration role: shared vocabulary for kernel/user tooling that inspects or configures PHYs through MDIO, especially clause 45 addressing and register interpretation.
- Risks: very easy to misuse because register meanings depend on MMD and PHY technology; some names are kept for backward compatibility even when more specific PMA/PCS names are preferred.
- Study notes: do not read this linearly. Group it into address model, base registers, media-specific extensions, AN/EEE, BASE-T1, interrupt/LASI, and finally clause-45 PHY-ID encoding.

## `sources/bpf-next/include/uapi/linux/media-bus-format.h`
- Purpose: numeric registry of media-bus pixel/data formats used on internal video links.
- Important symbols: `MEDIA_BUS_FMT_*` across RGB, YUV/greyscale, Bayer, JPEG, vendor-specific, HSV, metadata, with stable explicit numeric assignments.
- Dependencies/configuration: standalone constant header.
- Integration role: consumed by V4L2 subdevice/media-controller pipelines to negotiate source/sink bus formats on pads and links.
- Risks: names encode transfer packing, endianness, component order, padding, and samples-per-pixel; confusing similarly named formats is a common interoperability bug. Values are intentionally explicit and insertion-stable.
- Study notes: the introductory comment explains the naming grammar (`1X16`, `2X8`, `PADHI`, `BE/LE`, etc.); that is the key to decoding unfamiliar format constants.

## `sources/bpf-next/include/uapi/linux/media.h`
- Purpose: core media-controller UAPI: device info, entity/pad/link topology, interface typing, and request API ioctls.
- Important symbols: `media_device_info`, entity function constants `MEDIA_ENT_F_*`, pad/link flags, `media_entity_desc`, `media_pad_desc`, `media_link_desc`, `media_links_enum`, interface type constants, v2 topology structs (`media_v2_*`), and `MEDIA_IOC_*` / request ioctls.
- Dependencies/configuration: depends on ioctl/types; exposes both legacy entity API and newer 4.19+ topology API with version helper macros `MEDIA_V2_*`.
- Integration role: userspace enumerates a media graph, understands node/subdevice relationships, configures links, and allocates media requests for synchronized control/buffer operations.
- Risks: legacy and v2 APIs coexist. Some symbols are kept only to avoid userspace breakage, and comments explicitly warn against using legacy type-range logic for new code. Packed v2 structs are ABI-sensitive.
- Study notes: separate “legacy entity enumeration” from “next-gen topology API.” The request API is a third layer and easy to miss.

## `sources/bpf-next/include/uapi/linux/media/amlogic/c3-isp-config.h`
- Purpose: driver-specific V4L2 ISP parameter/statistics ABI for the Amlogic C3 ISP.
- Important symbols: max-zone constants; stats structs for AWB/AE/AF; `c3_isp_stats_info`; parameter block version/type enums; per-block config structs (`awb_gains`, `awb_config`, `ae_config`, `af_config`, `pst_gamma`, `ccm`, `csc`, `blc`); `C3_ISP_PARAMS_MAX_SIZE`; `c3_isp_params_cfg`.
- Dependencies/configuration: builds on generic `linux/media/v4l2-isp.h`; aliases generic block header/flags and uses explicit alignment attributes. Kernel-only `static_assert` checks compatibility with `v4l2_isp_params_buffer`.
- Integration role: userspace submits frame-parameter blocks and receives statistics buffers for 3A algorithms through a driver-specific yet generic-V4L2-ISP-shaped ABI.
- Risks: many numeric fields are fixed-point (`Q4.8`, `Q4.12`) or bounded by hardware-specific maxima; the parameter buffer is concatenated variable blocks, so `header.type`, `header.size`, zeroed reserved fields, and total `data_size` must all be coherent.
- Study notes: read this in two halves: statistics memory layout first, then the block-based parameters format. The comments document intended tap points and scaling/coordinate domains better than the field names do.

## `sources/bpf-next/include/uapi/linux/media/arm/mali-c55-config.h`
- Purpose: ARM Mali-C55 ISP userspace ABI for capabilities, statistics layout, and block-based ISP parameter programming.
- Important symbols: capability control `V4L2_CID_MALI_C55_CAPABILITIES` plus `MALI_C55_GPS_*`; statistics structs (`mali_c55_ae_1024bin_hist`, `mali_c55_ae_5bin_hist`, `mali_c55_awb_average_ratios`, `mali_c55_af_statistics`, `mali_c55_stats_buffer`); parameter block type enums; numerous block structs for AEXP histograms/weights, digital gain, AWB gains/config, mesh shading config/selection; `MALI_C55_PARAMS_MAX_SIZE`.
- Dependencies/configuration: depends on V4L2 controls and generic `v4l2-isp` block-header definitions. Many structs are `packed`, reflecting hardware buffer layout.
- Integration role: supports rich ISP control from userspace 3A/image pipelines, with statistics returned in hardware-native packed formats and parameters submitted as typed blocks.
- Risks: several stats fields use custom floating-point or fixed-point encodings; mesh shading layout is large and bit-packed; some config combinations can silently bias statistics toward only subsets of Bayer components, as the comments warn for AEXP decimation.
- Study notes: this header is unusually well documented. The most important learning points are the histogram packing rules, the AWB acceptance-region semantics, and the mesh-shading memory layout/blending model.
