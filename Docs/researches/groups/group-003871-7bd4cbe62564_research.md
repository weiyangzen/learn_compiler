## `sources/bpf-next/include/uapi/linux/gen_stats.h`
Purpose: UAPI definitions for generic traffic-control statistics objects exported over netlink.
Important symbols: `TCA_STATS_*` enumerates attribute IDs; `gnet_stats_basic`, `gnet_stats_rate_est`, `gnet_stats_rate_est64`, `gnet_stats_queue`, and `gnet_estimator` define fixed ABI payloads for byte/packet counts, queue metrics, and estimator config.
Dependencies/integration: Includes only `<linux/types.h>` and is intended to be embedded in rtnetlink/tc message attributes elsewhere.
Risks/study notes: `gnet_stats_basic` mixes `__u64` and `__u32`, so alignment/packing matters for userspace parsers; both 32-bit and 64-bit rate estimator variants exist, implying compatibility pressure around counter width.

## `sources/bpf-next/include/uapi/linux/genetlink.h`
Purpose: Core Generic Netlink UAPI shared by all generic-netlink families.
Important symbols: `GENL_NAMSIZ`, `GENL_MIN_ID/MAX_ID`, `struct genlmsghdr`, controller command enums `CTRL_CMD_*`, and attribute enums `CTRL_ATTR_*`/`CTRL_ATTR_OP_*`/`CTRL_ATTR_MCAST_GRP_*`/`CTRL_ATTR_POLICY_*`.
Dependencies/integration: Builds on `<linux/netlink.h>` and provides the framing and controller-family schema used by userland to discover generic-netlink families, ops, multicast groups, and policies.
Risks/study notes: Controller enums are ABI-stable numeric IDs; `GENL_HDRLEN` uses `NLMSG_ALIGN`, so message construction must honor netlink alignment.

## `sources/bpf-next/include/uapi/linux/genwqe/genwqe_card.h`
Purpose: Large ioctl/MMIO UAPI for IBM GenWQE accelerator cards, covering register access, DMA command submission, memory pinning, and flash/bitstream operations.
Important symbols: Extensive register-offset macros (`IO_SLU_*`, `IO_HSU_*`, `IO_APP_*`), command/result constants (`DDCB_*`, `SLCMD_*`), DMA translation helpers `ATS_SET_FLAGS`/`ATS_GET_FLAGS`, and ABI structs such as `genwqe_reg_io`, `genwqe_ddcb_cmd`, `genwqe_mem`, `genwqe_bitstream`, `genwqe_debug_data`.
Dependencies/integration: Depends on `<linux/types.h>` and `<linux/ioctl.h>`; designed for userspace tools talking to `/dev/genwqe` and coordinating with driver-managed DMA mappings and hardware queueing.
Risks/study notes: This is strongly ABI- and layout-sensitive; unions, timestamps, and ATS nibble encoding must match hardware expectations exactly. `GENWQE_EXECUTE_DDCB` explicitly documents kernel-side copy-in/copy-out behavior, which matters for security review and userspace marshaling.

## `sources/bpf-next/include/uapi/linux/gfs2_ondisk.h`
Purpose: On-disk format definitions for GFS2 metadata, journal records, directories, quotas, and extended attributes.
Important symbols: Global constants (`GFS2_MAGIC`, format and metatype IDs), endian-tagged structs like `gfs2_meta_header`, `gfs2_sb`, `gfs2_rgrp`, `gfs2_dinode`, `gfs2_dirent`, `gfs2_leaf`, `gfs2_ea_header`, `gfs2_log_header`, and many flag sets (`GFS2_DIF_*`, `GFS2_LOG_HEAD_*`, `IFA`-style EA/log flags).
Dependencies/integration: Includes `<linux/types.h>` only; this is consumed by kernel filesystem code and userspace fsck/debugging tools that parse raw disk blocks.
Risks/study notes: Almost every field is big-endian (`__be*`), so naive host-endian access is wrong. Comments show compatibility baggage from gfs1 and versioned log headers, so readers/writers must preserve old-layout semantics and reserved fields.

## `sources/bpf-next/include/uapi/linux/gpib.h`
Purpose: Common status/flag definitions for the GPIB userspace API.
Important symbols: `ibsta_bit_numbers`, `ibsta_bits`, EOS flags `REOS/XEOS/BIN`, bus control-line bitmasks, parallel-poll bits, and `gpib_events`.
Dependencies/integration: Pure constant header with no includes; paired with `gpib_ioctl.h` for actual ioctl transport.
Risks/study notes: Bit positions are ABI-defining because userspace interprets returned `ibsta` masks directly; `device_status_mask` vs `board_status_mask` documents two different status domains.

## `sources/bpf-next/include/uapi/linux/gpib_ioctl.h`
Purpose: ioctl argument structs and ioctl number assignments for Linux GPIB device control.
Important symbols: Request structs such as `gpib_read_write_ioctl`, `gpib_wait_ioctl`, `gpib_board_info_ioctl`, `gpib_ppoll_config_ioctl`, and enum `gpib_ioctl` defining `IBRD`, `IBWRT`, `IBWAIT`, `IBRSP`, `IBONL`, etc.
Dependencies/integration: Includes `<asm/ioctl.h>` and `<linux/types.h>`; meant for character-device control paths that use status/flag definitions from `gpib.h`.
Risks/study notes: Several structs expose raw user pointers as `__u64`, so 32/64-bit compatibility is important. Bitfields inside `gpib_board_info_ioctl` and `gpib_ppoll_config_ioctl` are compiler-layout-sensitive and worth extra ABI scrutiny.

## `sources/bpf-next/include/uapi/linux/gpio.h`
Purpose: Main GPIO character-device UAPI, containing both modern ABI v2 and deprecated ABI v1.
Important symbols: v2 types `gpiochip_info`, `gpio_v2_line_flag`, `gpio_v2_line_attribute`, `gpio_v2_line_config`, `gpio_v2_line_request`, `gpio_v2_line_info`, `gpio_v2_line_event`, plus legacy v1 structs and ioctls (`gpiohandle_request`, `gpioevent_request`, `GPIO_GET_LINEHANDLE_IOCTL`, etc.).
Dependencies/integration: Uses `<linux/const.h>`, `<linux/ioctl.h>`, `<linux/types.h>`; consumed by libgpiod-like tooling and direct userspace ioctl callers.
Risks/study notes: The header explicitly preserves alignment with `__aligned_u64` and padding arrays, so structure layout is central. v1 is deprecated but still shipped, meaning any code interacting with mixed environments must distinguish v1/v2 ioctl families carefully.

## `sources/bpf-next/include/uapi/linux/gsmmux.h`
Purpose: UAPI for the `n_gsm` line discipline and its mux/network/DLCI configuration ioctls.
Important symbols: `GSM_FL_RESTART`, `gsm_config`, `gsm_netconfig`, `gsm_config_ext`, `gsm_dlci_config`, and ioctls `GSMIOC_GETCONF`, `GSMIOC_ENABLE_NET`, `GSMIOC_SETCONF_EXT`, `GSMIOC_SETCONF_DLCI`.
Dependencies/integration: Includes `<linux/if.h>` for `IFNAMSIZ`, plus ioctl/types headers. Intended for tty line-discipline setup and modem mux management.
Risks/study notes: Timer units are 1/100s throughout, an easy semantic pitfall. Several fields are documented as “must be zero”/reserved, suggesting forward-compat requirements for userspace.

## `sources/bpf-next/include/uapi/linux/gtp.h`
Purpose: Minimal generic-netlink UAPI for GTP PDP context management.
Important symbols: multicast group name `GTP_GENL_MCGRP_NAME`, command enum `GTP_CMD_*`, version enum `GTP_V0/V1`, and attribute enum `GTPA_*`.
Dependencies/integration: No includes here; this is a family-specific schema layered on generic netlink infrastructure defined elsewhere.
Risks/study notes: Attribute names encode protocol-version splits (`GTPA_TID` only for v0, `GTPA_I_TEI/O_TEI` for v1). `GTPA_SGSN_ADDRESS` is kept as a legacy alias to `GTPA_PEER_ADDRESS`.

## `sources/bpf-next/include/uapi/linux/handshake.h`
Purpose: Auto-generated generic-netlink UAPI for the `handshake` family.
Important symbols: `HANDSHAKE_FAMILY_NAME/VERSION`, enums for handler classes, message/auth types, per-command attribute spaces (`HANDSHAKE_A_ACCEPT_*`, `HANDSHAKE_A_DONE_*`), commands `HANDSHAKE_CMD_READY/ACCEPT/DONE`, and multicast groups.
Dependencies/integration: Generated from YAML (`Documentation/netlink/specs/handshake.yaml`), so it is part of the YNL/netlink spec pipeline and should match machine-readable schemas elsewhere.
Risks/study notes: Auto-generated headers are usually source-of-truth for ABI numbers, so hand edits are forbidden. Separate attribute namespaces per operation imply userspace decoders must scope attributes by command.

## `sources/bpf-next/include/uapi/linux/hash_info.h`
Purpose: Enumerates kernel-known hash algorithms for UAPI consumers.
Important symbols: `enum hash_algo` from `HASH_ALGO_MD4` through SHA-3 and Streebog variants, ending in `HASH_ALGO__LAST`.
Dependencies/integration: Standalone enum header used where algorithms are represented numerically across kernel/userspace boundaries.
Risks/study notes: Enum order is ABI-relevant if values are serialized; additions must append to preserve compatibility.

## `sources/bpf-next/include/uapi/linux/hdlc.h`
Purpose: Small UAPI header for generic HDLC MTU/MRU sizing constants.
Important symbols: `HDLC_MAX_MTU` and `HDLC_MAX_MRU`.
Dependencies/integration: Referenced by networking/HDLC code and by interface-control headers that configure HDLC devices.
Risks/study notes: The disabled `#if 0` alternative shows historical sizing intent; current `HDLC_MAX_MRU` is policy, not derived mechanically.

## `sources/bpf-next/include/uapi/linux/hdlc/ioctl.h`
Purpose: Serial/HDLC protocol configuration types and constants for `if_settings`/ioctl-based network interface configuration.
Important symbols: clock/encoding/parity/LMI enums, and structs `sync_serial_settings`, `te1_settings`, `raw_hdlc_proto`, `fr_proto`, `fr_proto_pvc`, `fr_proto_pvc_info`, `cisco_proto`, `x25_hdlc_proto`.
Dependencies/integration: Pulled into `linux/if.h`; userspace passes these through `struct if_settings` for serial WAN and HDLC link configuration.
Risks/study notes: `IFNAMSIZ` is used without a local include, so this relies on inclusion context. Layout is plain C typedef structs, so cross-compiler ABI is simpler than bitfield-heavy UAPIs.

## `sources/bpf-next/include/uapi/linux/hdreg.h`
Purpose: Extensive legacy IDE/ATA userspace ABI for raw taskfiles, drive identify data, and many drive-control ioctls.
Important symbols: taskfile header sizes and flags, `ide_reg_valid_t`, `ide_task_request_t`, `hd_drive_cmd_hdr`, many ATA command constants (`WIN_*`, `SMART_*`, `SETFEATURES_*`), geometry struct `hd_geometry`, ioctl numbers `HDIO_*`, and legacy `struct hd_driveid`.
Dependencies/integration: Includes `<linux/types.h>` and conditionally exposes many non-kernel-only types. Used by low-level disk utilities interacting with old IDE interfaces.
Risks/study notes: This header is packed with legacy behavior and conditional exposure under `__KERNEL__`; userspace compatibility depends on exact field order in `hd_driveid`. Many comments explicitly note obsolete or broken interfaces, which is important for maintenance triage.

## `sources/bpf-next/include/uapi/linux/hid.h`
Purpose: Core HID protocol constants shared with userspace.
Important symbols: USB HID class/subclass/protocol values, `enum hid_report_type`, `enum hid_class_request`, descriptor type macros `HID_DT_*`, and `HID_MAX_DESCRIPTOR_SIZE`.
Dependencies/integration: Standalone protocol header used by higher-level HID UAPIs like `hidraw.h` and likely hiddev tooling.
Risks/study notes: Report-type enum values intentionally differ from the wire-spec numbering comment, so code must use named constants rather than assume raw HID spec numbers.

## `sources/bpf-next/include/uapi/linux/hiddev.h`
Purpose: Older structured HID userspace API for parsing reports/usages/collections via ioctls.
Important symbols: structs `hiddev_event`, `hiddev_devinfo`, `hiddev_report_info`, `hiddev_field_info`, `hiddev_usage_ref`, `hiddev_usage_ref_multi`, report/field constants, and `HIDIOC*` ioctls.
Dependencies/integration: Includes `<linux/types.h>` only; sits above raw HID and exposes parsed report-descriptor concepts.
Risks/study notes: This API is very stateful: comments describe multi-step `GUSAGE/SUSAGE/SREPORT` sequences and report traversal. Large fixed arrays (`HID_MAX_MULTI_USAGES`) make structure size notable for ABI and stack usage.

## `sources/bpf-next/include/uapi/linux/hidraw.h`
Purpose: Raw HID character-device UAPI for direct descriptor and report I/O.
Important symbols: `hidraw_report_descriptor`, `hidraw_devinfo`, `HIDIOCGRDESC*`, `HIDIOCGRAW*`, `HIDIOCSFEATURE/GFEATURE`, `HIDIOCSINPUT/OUTPUT`, `HIDIOCREVOKE`, and device limits like `HIDRAW_MAX_DEVICES`.
Dependencies/integration: Depends on `linux/hid.h` for descriptor size and on `linux/types.h`; designed for unparsed access to HID devices.
Risks/study notes: Feature/input/output ioctls encode variable buffer length into ioctl numbers, so callers must size buffers precisely. `HIDIOCREVOKE` indicates explicit access invalidation support that consumers must handle.

## `sources/bpf-next/include/uapi/linux/hpet.h`
Purpose: UAPI for HPET timer character-device control.
Important symbols: `struct hpet_info`, `HPET_INFO_PERIODIC`, ioctls `HPET_IE_ON/OFF`, `HPET_INFO`, `HPET_EPI/DPI`, `HPET_IRQFREQ`, and `MAX_HPET_TBS`.
Dependencies/integration: Includes `<linux/compiler.h>` only; intended for `/dev/hpet`-style interfaces.
Risks/study notes: Uses `unsigned long` in ABI struct and ioctl payloads, so 32/64-bit userspace compatibility needs care.

## `sources/bpf-next/include/uapi/linux/hsi/cs-protocol.h`
Purpose: Character-device ABI for Nokia/HSI cmt-speech transport, including command words, buffer mmap layout, and ioctls.
Important symbols: `CS_CMD()` encoding and related event IDs, feature flags `CS_FEAT_*`, states `CS_STATE_*`, buffer/layout structs `cs_buffer_config`, `cs_timestamp`, `cs_mmap_config_block`, and ioctls `CS_GET_STATE`, `CS_SET_WAKELINE`, `CS_CONFIG_BUFS`.
Dependencies/integration: Includes `<linux/types.h>` and `<linux/ioctl.h>`; intended for `/dev/cmt_speech` plus `mmap()`-based shared-buffer operation.
Risks/study notes: The command encoding splits command/domain into high bits, which userspace must decode manually. `cs_mmap_config_block` documents a shared-memory ABI, making offset correctness critical.

## `sources/bpf-next/include/uapi/linux/hsi/hsi_char.h`
Purpose: Simpler HSI character-device ioctl ABI for RX/TX configuration, reset, PM, and break signaling.
Important symbols: `HSC_*` ioctl helpers and commands, PM/mode/flow/arbitration constants, `hsc_rx_config`, and `hsc_tx_config`.
Dependencies/integration: Includes only `<linux/types.h>`; layered on generic ioctl macros via local wrappers.
Risks/study notes: `HSC_GET_RX`/`GET_TX` are declared with `_IOW`, not `_IOR/_IOWR`, so callers must follow kernel expectations rather than infer direction from the name.

## `sources/bpf-next/include/uapi/linux/hsr_netlink.h`
Purpose: Generic-netlink attribute/command IDs for HSR/PRP node state management and notifications.
Important symbols: attribute enum `HSR_A_*` and command enum `HSR_C_*`.
Dependencies/integration: Family-specific schema used with generic netlink elsewhere.
Risks/study notes: Minimal header, but IDs are stable ABI. Separate attrs for both interface ages/sequences and dual node addresses reflect HSR/PRP redundancy state exposure.

## `sources/bpf-next/include/uapi/linux/hw_breakpoint.h`
Purpose: Minimal constants for hardware breakpoint length and access-type encoding.
Important symbols: `HW_BREAKPOINT_LEN_*`, `HW_BREAKPOINT_R/W/RW/X`, and `HW_BREAKPOINT_INVALID`.
Dependencies/integration: Standalone header likely shared with perf/ptrace-style breakpoint configuration paths.
Risks/study notes: `HW_BREAKPOINT_INVALID` is an intentionally invalid combination (`RW|X`), useful for validation logic.

## `sources/bpf-next/include/uapi/linux/hyperv.h`
Purpose: Very large Hyper-V guest/host utility ABI covering VSS snapshotting, file copy, and KVP/IP injection messaging.
Important symbols: framework versions, VSS ops and structs (`hv_vss_*`), file-copy ops/headers (`hv_fcopy_*`), KVP pools/ops/status codes, and packed message structs like `hv_kvp_msg`, `hv_kvp_ipaddr_value`, `hv_kvp_ip_msg`.
Dependencies/integration: Includes `<linux/types.h>` only; shared between kernel Hyper-V utility drivers and userspace daemons that complete host/guest transactions.
Risks/study notes: Nearly every message is `__attribute__((packed))`, reflecting wire/host protocol constraints. Comments call out messages larger than `sizeof(struct hv_vss_msg)`, so buffer sizing must follow protocol max sizes, not C struct size.

## `sources/bpf-next/include/uapi/linux/i2c-dev.h`
Purpose: Character-device ioctl ABI for `/dev/i2c-*`.
Important symbols: ioctl numbers `I2C_RETRIES`, `I2C_TIMEOUT`, `I2C_SLAVE`, `I2C_FUNCS`, `I2C_RDWR`, `I2C_SMBUS`; structs `i2c_smbus_ioctl_data` and `i2c_rdwr_ioctl_data`; max message count constants.
Dependencies/integration: Includes types/compiler headers but relies on declarations from `i2c.h` such as `struct i2c_msg` and `union i2c_smbus_data`.
Risks/study notes: `__user` annotations appear in UAPI struct members, documenting pointer semantics. Combined transfers via `I2C_RDWR` are capped at 42 messages, a hard ABI/runtime limit.

## `sources/bpf-next/include/uapi/linux/i2c.h`
Purpose: Core I2C/SMBus transaction and capability definitions shared by kernel and userspace.
Important symbols: `struct i2c_msg` and its flags, adapter capability bits `I2C_FUNC_*`, `union i2c_smbus_data`, read/write markers, and SMBus transaction type constants `I2C_SMBUS_*`.
Dependencies/integration: Fundamental protocol header used by `i2c-dev.h` and in-kernel adapter/client code.
Risks/study notes: Documentation in comments is unusually rich and should be treated as behavioral contract. `I2C_M_RECV_LEN` changes length semantics dynamically, so buffer sizing and capability checks are essential.

## `sources/bpf-next/include/uapi/linux/i2o-dev.h`
Purpose: Comprehensive UAPI for I2O controller management, parameter access, software download/upload, event handling, and topology tables.
Important symbols: ioctl definitions `I2OGETIOPS` through `I2OPASSTHRU`, command structs (`i2o_cmd_*`), event structs, HRT/LCT/status table structs, class/subclass constants, event indicator bits, and vendor/software-module IDs.
Dependencies/integration: Includes ioctl/types headers; used by userspace management utilities talking to I2O control devices and parsing controller topology/state.
Risks/study notes: Many structs contain raw user pointers and bitfields, which complicates compat handling. This is a legacy, broad-surface ABI with many embedded protocol tables; exact field layout is critical.

## `sources/bpf-next/include/uapi/linux/i8k.h`
Purpose: Dell laptop SMM BIOS ioctl/procfs interface.
Important symbols: `I8K_PROC`, `I8K_PROC_FMT`, ioctl constants `I8K_BIOS_VERSION` through `I8K_SET_FAN`, fan IDs/speeds, volume-key bits, and AC/battery constants.
Dependencies/integration: Standalone header for the `i8k` driver’s procfs/ioctl userspace.
Risks/study notes: Comments explicitly mark some ioctls as broken-size historical ABIs, so callers cannot trust nominal payload meanings from the `_IOR` type alone.

## `sources/bpf-next/include/uapi/linux/icmp.h`
Purpose: IPv4 ICMP protocol definitions, message/code constants, packet structs, socket filter API, and RFC 4884/8335 extensions.
Important symbols: ICMP type/code macros, `struct icmphdr`, `ICMP_FILTER` and `struct icmp_filter`, plus extension structs `icmp_ext_hdr`, `icmp_extobj_hdr`, `icmp_ext_echo_iio`.
Dependencies/integration: Includes byte-order, `if.h`, and IPv6 address definitions for extension payloads. Used by raw sockets, packet parsers, and diagnostic tools.
Risks/study notes: Bitfield layout in `icmp_ext_hdr` depends on endian macros. Extension-object parsing is length/class-based, so consumers must not assume fixed payload sizes beyond the base headers.

## `sources/bpf-next/include/uapi/linux/icmpv6.h`
Purpose: IPv6 ICMP protocol definitions including ND/router-advertisement bitfields and socket filters.
Important symbols: `struct icmp6hdr`, accessor macros (`icmp6_identifier`, `icmp6_router_pref`, etc.), ICMPv6 type/code constants, `ICMPV6_FILTER` and `struct icmp6_filter`, MLDv2 constants.
Dependencies/integration: Includes types and byte-order headers; used by networking stacks, raw-socket tools, and neighbor-discovery aware parsers.
Risks/study notes: Nested bitfields in `u_nd_advt` and `u_nd_ra` are endianness-sensitive. Macro aliases over union fields make the struct ergonomic but easy to misuse if raw layout assumptions are wrong.

## `sources/bpf-next/include/uapi/linux/idxd.h`
Purpose: Userspace ABI for Intel DSA/IAX accelerator descriptors, completion records, opcodes, flags, and driver status codes.
Important symbols: driver soft-error enum `idxd_scmd_stat`, descriptor flag macros `IDXD_OP_FLAG_*`, opcode enums `dsa_opcode`/`iax_opcode`, completion-status enums, and packed hardware-facing structs `dsa_hw_desc`, `iax_hw_desc`, `dsa_completion_record`, `iax_completion_record`.
Dependencies/integration: Includes `<linux/types.h>` only; intended for direct userspace submission/completion handling against accelerator work queues.
Risks/study notes: This file is highly hardware-layout-sensitive: packed structs, bitfields, unions, and volatile status bytes must match device expectations exactly. Descriptor unions multiplex many opcode-specific interpretations, so incorrect opcode/field pairing is a major correctness risk.

## `sources/bpf-next/include/uapi/linux/if.h`
Purpose: Core networking interface UAPI: interface names, flags, HDLC-related settings hooks, `ifreq`, `ifconf`, and operational/link-mode enums.
Important symbols: `IFNAMSIZ`, `enum net_device_flags`, interface/protocol type constants (`IF_IFACE_*`, `IF_PROTO_*`), `struct ifmap`, `struct if_settings`, `struct ifreq`, `struct ifconf`, and many `ifr_*` accessor macros.
Dependencies/integration: Includes libc-compat/socket/compiler headers and also `linux/hdlc/ioctl.h`, making it a central dependency for many networking ioctls.
Risks/study notes: This is classic ioctl ABI territory where union overlay and libc compatibility macros matter heavily. Many flags are marked volatile or sysfs-togglable, which is useful for interpreting whether userspace writes are expected to persist.

## `sources/bpf-next/include/uapi/linux/if_addr.h`
Purpose: rtnetlink address-message header and attribute definitions for interface address configuration.
Important symbols: `struct ifaddrmsg`, attribute enum `IFA_*`, address flags `IFA_F_*`, `struct ifa_cacheinfo`, and protocol constants `IFAPROT_*`.
Dependencies/integration: Includes `<linux/netlink.h>`; used in RTM_NEWADDR/DELADDR/GETADDR message encoding.
Risks/study notes: The comment clarifying `IFA_ADDRESS` versus `IFA_LOCAL` on point-to-point links is essential. `IFA_FLAGS` can override the 8-bit `ifa_flags` field with a u32 attribute, so parsers must prefer the attribute when present.

## `sources/bpf-next/include/uapi/linux/if_addrlabel.h`
Purpose: Netlink UAPI for IPv6 address-label configuration.
Important symbols: `struct ifaddrlblmsg` and attributes `IFAL_ADDRESS` / `IFAL_LABEL`.
Dependencies/integration: Standalone small rtnetlink-family header used with address-label management.
Risks/study notes: `ifal_seq` suggests ordered update semantics; otherwise this is a very small, ABI-stable schema.

## `sources/bpf-next/include/uapi/linux/if_alg.h`
Purpose: AF_ALG socket address and control-option definitions for the kernel crypto userspace interface.
Important symbols: `struct sockaddr_alg`, variable-length `struct sockaddr_alg_new`, `struct af_alg_iv`, socket options `ALG_SET_*`, and op selectors `ALG_OP_DECRYPT/ENCRYPT`.
Dependencies/integration: Includes `<linux/types.h>`; consumed by userspace using AF_ALG sockets for hash/cipher/compression operations.
Risks/study notes: The header explicitly documents the post-v4.12 variable-length algorithm-name extension, so code that needs long names should not use plain `sockaddr_alg`. `af_alg_iv` uses a counted flexible array, making allocation size part of the ABI contract.

## `sources/bpf-next/include/uapi/linux/if_arcnet.h`
Purpose: ARCnet frame/header definitions and protocol IDs.
Important symbols: ARC protocol IDs (`ARC_P_*`), address/header sizes, RFC1201/RFC1051/ether-encap structs, low-level `arc_hardware`, and full frame header `struct archdr`.
Dependencies/integration: Includes `<linux/if_ether.h>` for embedded Ethernet header use in encapsulation mode.
Risks/study notes: Flexible-array payloads and multiple encapsulation unions mean decoders must choose layout by protocol ID. Comments note that “cookie” fields in `arc_cap` are not actually transmitted.

## `sources/bpf-next/include/uapi/linux/if_arp.h`
Purpose: ARP protocol and ARP-related ioctl definitions.
Important symbols: hardware type constants `ARPHRD_*`, opcode constants `ARPOP_*`, ioctl structs `arpreq`/`arpreq_old`, ARP entry flags `ATF_*`, and `struct arphdr`.
Dependencies/integration: Includes `<linux/netdevice.h>`; central to socket/ioctl interfaces and link-layer type identification across networking code.
Risks/study notes: `ARPHRD_*` is a large shared namespace used far beyond ARP itself. `arpreq_old` exists for compatibility, so ioctl handlers and tooling may need to support both layouts.

## `sources/bpf-next/include/uapi/linux/if_bonding.h`
Purpose: Bonding-driver userspace ABI for configuration, status queries, and 802.3ad stats/constants.
Important symbols: bond mode constants, link/state constants, hashing policies, `ifbond`, `ifslave`, `ad_info`, old ioctl numbers `BOND_*_OLD`, and nested xstats enums.
Dependencies/integration: Includes `if.h`, `types.h`, and `if_ether.h`; used by legacy `ifenslave`-style tooling and netlink/xstats consumers.
Risks/study notes: Mixes obsolete ioctl API with newer stats definitions, reflecting long compatibility history. `BOND_ABI_VERSION` is the key visible compatibility marker.

## `sources/bpf-next/include/uapi/linux/if_bridge.h`
Purpose: Large bridge UAPI covering legacy `brctl` ioctls, rtnetlink AF-spec bridge attrs, VLAN DB, MDB, MRP, CFM, MST, querier info, and bridge stats.
Important symbols: legacy `BRCTL_*`, bridge state constants, bridge info structs, `IFLA_BRIDGE_*` attr namespaces, VLAN flags and structs, MRP/CFM/MST nested enums/structs, MDB schemas, xstats structs, and boolean option infrastructure `br_boolopt_multi`.
Dependencies/integration: Includes Ethernet and IPv6 headers; this is the main schema header for bridge-related netlink and old ioctl tooling.
Risks/study notes: This file defines many nested netlink attribute trees; correct scoping of nested enums is critical. It also contains both deprecated `brctl` ABI and modern rtnetlink ABI, so userspace must not conflate them.

## `sources/bpf-next/include/uapi/linux/if_eql.h`
Purpose: Equalizer load-balancer ioctl API for serial interfaces.
Important symbols: defaults (`EQL_DEFAULT_*`), ioctls `EQL_ENSLAVE` through `EQL_SETMASTRCFG`, and config/request structs `master_config_t`, `slave_config_t`, `slaving_request_t`.
Dependencies/integration: Uses `SIOCDEVPRIVATE` ioctls and `HZ` without local includes, implying dependence on inclusion context/kernel UAPI environment.
Risks/study notes: The use of `HZ` in UAPI-visible defaults is unusual and potentially libc-hostile if included standalone. This is a small, legacy interface.

## `sources/bpf-next/include/uapi/linux/if_ether.h`
Purpose: Ethernet constants, EtherType assignments, frame sizes, and `struct ethhdr`.
Important symbols: length/MTU constants (`ETH_ALEN`, `ETH_HLEN`, `ETH_DATA_LEN`, etc.), extensive EtherType namespace `ETH_P_*`, and packed `struct ethhdr`.
Dependencies/integration: Foundational networking header reused by many other headers in this manifest and across packet/socket tooling.
Risks/study notes: `ETH_P_802_3_MIN` is the key DIX-vs-802.3 discriminator. Numerous unofficial/internal protocol IDs are documented, so tools should not assume all values are IANA-standard.

## `sources/bpf-next/include/uapi/linux/if_fc.h`
Purpose: Fibre Channel-over-networking header definitions for Linux networking interfaces.
Important symbols: address/header size constants, LLC/SNAP constants, and structs `fch_hdr` and `fcllc`.
Dependencies/integration: Includes `<linux/types.h>` only; provides the Linux-visible encapsulation header, not the full FC wire header.
Risks/study notes: Comments explicitly say the real FC frame header is built in the driver, so this header represents a Linux-specific abstraction rather than the entire protocol.

## `sources/bpf-next/include/uapi/linux/if_fddi.h`
Purpose: FDDI framing, size constants, frame-control masks, LLC/SNAP headers, and composite frame header definitions.
Important symbols: `FDDI_K_*` constants, FC-byte masks/values, structs `fddi_8022_1_hdr`, `fddi_8022_2_hdr`, `fddi_snap_hdr`, and `fddihdr`.
Dependencies/integration: Includes `<linux/types.h>`; used by packet parsers and networking code handling FDDI frames.
Risks/study notes: All public structs are packed, matching on-wire layout. Frame-control macros encode multiple bitfields, so decoding should use masks rather than magic values.

## `sources/bpf-next/include/uapi/linux/if_hippi.h`
Purpose: HIPPI networking header, size constants, LLC/SNAP definitions, statistics struct, and packet-header layouts.
Important symbols: `HIPPI_*` sizing constants, `hipnet_statistics`, `hippi_fp_hdr`, `hippi_le_hdr`, `hippi_snap_hdr`, and `hippi_hdr`.
Dependencies/integration: Includes byte-order/types headers; supports HIPPI packet formatting in networking code.
Risks/study notes: Several headers use endian-dependent bitfields. Comments note RFC 2067 field-order oddities in SNAP, which is a useful interoperability warning.

## `sources/bpf-next/include/uapi/linux/if_infiniband.h`
Purpose: Minimal InfiniBand network-interface constant header.
Important symbols: `INFINIBAND_ALEN` defining IPoIB hardware address length.
Dependencies/integration: Standalone constant likely consumed by generic networking code and userspace that formats link-layer addresses.
Risks/study notes: Extremely small header; the main study point is that IPoIB uses 20-byte link-layer addresses rather than Ethernet-like 6-byte ones.
