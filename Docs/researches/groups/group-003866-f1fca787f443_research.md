## `sources/bpf-next/include/uapi/linux/ax25.h`
Purpose: UAPI contract for Linux AX.25 amateur radio sockets and control operations: socket addressing, per-socket tunables, route/control structs, and ioctl numbers.

Important symbols/configuration: `AX25_MTU`, `AX25_MAX_DIGIS`, option IDs like `AX25_WINDOW`/`AX25_PACLEN`, private ioctls `SIOCAX25*`, address types `ax25_address`, `sockaddr_ax25`, `full_sockaddr_ax25`, route/control payloads, and two info structs where `ax25_info_struct_deprecated` is explicitly marked for removal.

Dependencies/integration: Includes `<linux/socket.h>` for `__kernel_sa_family_t` and `SIOCPROTOPRIVATE`. This header is consumed by user space networking tools and AX.25-aware applications building `sockaddr` payloads or issuing protocol ioctls.

Risks: ABI depends on exact struct layouts and on the unusual 7-byte shifted-ASCII callsign representation. `#define sax25_uid sax25_ndigis` is an aliasing convenience that can obscure intent. Deprecated info struct should not be used for new tooling.

Study notes: Treat all numeric constants as externally visible ABI. Pay attention to variable-length address handling in `sockaddr_ax25` versus fixed-size `full_sockaddr_ax25`.

## `sources/bpf-next/include/uapi/linux/batadv_packet.h`
Purpose: Wire-format definition header for batman-adv packets: routing OGMs, ELP, ICMP/TP meter, unicast/broadcast/multicast/fragment/coded packets, TVLV containers, and related enums/flags.

Important symbols/configuration: Packet type enums (`batadv_packettype`, `batadv_subtype`, `batadv_icmp_packettype`, `batadv_tvlv_type`), compatibility constant `BATADV_COMPAT_VERSION`, packed wire structs such as `batadv_ogm_packet`, `batadv_ogm2_packet`, `batadv_frag_packet`, `batadv_unicast_tvlv_packet`, and flexible-array TVLV payloads like `batadv_tvlv_tt_data`. `BATADV_OGM_HLEN`, `BATADV_ELP_HLEN`, `BATADV_ICMP_MAX_PACKET_SIZE` expose layout-derived sizes.

Dependencies/integration: Includes byteorder, Ethernet, and fixed-width type headers. This is shared between kernel and user space tooling like `batctl`, and it defines on-the-wire binary layouts, not just control-plane metadata.

Risks: ABI sensitivity is high because of `#pragma pack(2)`, explicit alignment comments, bitfields in `batadv_frag_packet` gated by endianness macros, mixed host/network byte order (`timestamp` intentionally host-endian), and flexible arrays annotated with `__counted_by_be(num_vlan)`. Any consumer must honor endianness and exact struct sizes.

Study notes: Separate “general header” fields repeated across packet families from payload-specific content. The comments explain why 2-byte packing is required to preserve Ethernet payload alignment; that rationale is central when auditing compatibility.

## `sources/bpf-next/include/uapi/linux/batman_adv.h`
Purpose: Netlink/rtnetlink UAPI for batman-adv control and status querying: multicast groups, translation-table flags, gateway modes, netlink attributes, commands, TP meter stop reasons, and link-layer nested attributes.

Important symbols/configuration: `BATADV_NL_NAME`, multicast groups `BATADV_NL_MCAST_GROUP_CONFIG`/`TPMETER`, enums `batadv_tt_client_flags`, `batadv_mcast_flags_priv`, `batadv_gw_modes`, large attribute enum `batadv_nl_attrs`, command enum `batadv_nl_commands`, TP meter reason enum, and `batadv_ifla_attrs`.

Dependencies/integration: Pure constant header with no struct layouts. It provides the symbolic IDs used by generic netlink and rtnetlink clients to query mesh interfaces, hard interfaces, translation tables, originators, gateways, and configuration knobs.

Risks: Attribute and command numbering are ABI. The “add above here, update the policy” comments imply tight coupling to kernel-side netlink policy tables not shown here. Some flags mix public and private semantics; consumers should not assume private multicast flags are stable beyond this explicit UAPI.

Study notes: Read this as the control-plane companion to `batadv_packet.h`: this file names netlink-facing metadata, while `batadv_packet.h` defines mesh wire packets.

## `sources/bpf-next/include/uapi/linux/bcm933xx_hcs.h`
Purpose: Minimal UAPI description of the Broadcom Cable Modem firmware header format.

Important symbols/configuration: Single struct `bcm_hcs` with metadata fields such as `magic`, `control`, revision numbers, `build_date`, `filelen`, `ldaddress`, `filename[64]`, header checksum `hcs`, an opaque field `her_znaet_chto`, and payload `crc`.

Dependencies/integration: Includes `<linux/types.h>` only. Intended for firmware parsers, flash/update tooling, or validators that need the binary header layout.

Risks: No packing directive is present, so consumers rely on the default C layout matching the intended binary format. The field name `her_znaet_chto` is non-descriptive and signals undocumented semantics. Endianness is unspecified in field types.

Study notes: This header is layout-centric and sparse on semantics; any parser should treat it cautiously and avoid guessing field meaning beyond names/comments present here.

## `sources/bpf-next/include/uapi/linux/bfs_fs.h`
Purpose: On-disk format definitions and helper macros for the BFS filesystem.

Important symbols/configuration: Block constants `BFS_BSIZE_BITS`, `BFS_BSIZE`, `BFS_MAGIC`, inode/layout structs `bfs_inode`, `bfs_dirent`, `bfs_super_block`, directory sizing constants, vnode type values `BFS_VDIR`/`BFS_VREG`, and conversion helpers/macros such as `BFS_OFF2INO`, `BFS_INO2OFF`, `BFS_FILESIZE`, `BFS_FILEBLOCKS`, `BFS_UNCLEAN`.

Dependencies/integration: Includes `<linux/types.h>` but macros call `le32_to_cpu(...)` and reference `SB_RDONLY`, so effective use depends on additional kernel headers/context. This is a disk-format ABI between filesystem code and BFS images.

Risks: Little-endian fields are explicit in the structs, but some macros compare raw fields without conversion, e.g. `BFS_FILESIZE(ip)` checks `i_sblock == 0` directly. `BFS_UNCLEAN` assumes access to a superblock object with `s_flags`. Macro-heavy API can hide type/side-effect pitfalls.

Study notes: Distinguish raw on-disk fields from CPU-endian values. The helper macros are as important as the structs because they encode inode/block arithmetic and “unclean” state detection.

## `sources/bpf-next/include/uapi/linux/binfmts.h`
Purpose: Small UAPI header for execve/binfmt-related limits and aux-vector flags.

Important symbols/configuration: `MAX_ARG_STRLEN`, `MAX_ARG_STRINGS`, `BINPRM_BUF_SIZE`, and `AT_FLAGS_PRESERVE_ARGV0_BIT`/`AT_FLAGS_PRESERVE_ARGV0`.

Dependencies/integration: Includes `<linux/capability.h>` and forward-declares `struct pt_regs`, though this snippet does not use either directly. These constants are consumed by exec/binary-format handling and by user space mirroring kernel limits.

Risks: `MAX_ARG_STRLEN` depends on `PAGE_SIZE`, so consumers need the surrounding UAPI environment. The comment explicitly says the limit is “essentially random,” so it should be treated as an implementation guardrail rather than a semantic guarantee.

Study notes: This file exports only constants; there is no struct ABI here. The aux flag is relevant for interpreter/binfmt wrappers preserving `argv[0]`.

## `sources/bpf-next/include/uapi/linux/bits.h`
Purpose: UAPI bitmask helper macros for generating contiguous masks.

Important symbols/configuration: `__GENMASK(h, l)`, `__GENMASK_ULL(h, l)`, and `__GENMASK_U128(h, l)`.

Dependencies/integration: Relies on macros/types not defined here: `_UL`, `_ULL`, `_BIT128`, `__BITS_PER_LONG`, and `__BITS_PER_LONG_LONG`. This is intended as a low-level helper included from richer bit-operation environments.

Risks: On its own it is incomplete; misuse without the expected supporting macros will fail or miscompile. Shift/mask generation is sensitive to invalid `h/l` ranges and underlying integer width.

Study notes: This is infrastructure, not a standalone API. When tracing uses, check which companion headers provide the width and literal helpers.

## `sources/bpf-next/include/uapi/linux/blk-crypto.h`
Purpose: UAPI for block-device key management ioctls related to inline/block-layer crypto.

Important symbols/configuration: Argument structs `blk_crypto_import_key_arg`, `blk_crypto_generate_key_arg`, `blk_crypto_prepare_key_arg`; ioctl numbers `BLKCRYPTOIMPORTKEY`, `BLKCRYPTOGENERATEKEY`, `BLKCRYPTOPREPAREKEY`. All structs use `__u64` pointer/size fields and reserved space for extension.

Dependencies/integration: Includes `<linux/ioctl.h>` and `<linux/types.h>`. These ioctls share the block-device ioctl namespace and are meant for user space to exchange raw keys, long-term wrapped keys, and ephemeral wrapped keys with block devices.

Risks: Pointer fields are numeric `__u64`, so 32-bit user space and compat handling matter outside this header. Reserved fields must be zeroed/ignored according to kernel-side policy. The comments show tight ioctl-number allocation pressure in block ioctl space.

Study notes: The API is deliberately extensible: reserved arrays and split import/generate/prepare flows suggest long-lived ABI evolution without changing ioctl numbers.

## `sources/bpf-next/include/uapi/linux/blkdev.h`
Purpose: Defines block-specific `io_uring` command numbers, separate from traditional ioctl numbering.

Important symbols/configuration: `BLOCK_URING_CMD_DISCARD` using `_IO(0x12, 0)`.

Dependencies/integration: Includes ioctl/type headers. The comment ties this directly to `IORING_OP_URING_CMD`, so consumers use it in `io_uring` command submission rather than `ioctl()`.

Risks: Very small surface area, but the reuse of block major code `0x12` in a different command-number space is easy to confuse with ioctl handling if a consumer overlooks the comment.

Study notes: This header currently exports one uring command only; it is an extension point rather than a rich API.

## `sources/bpf-next/include/uapi/linux/blkpg.h`
Purpose: UAPI for block partition table editing through the `BLKPG` ioctl.

Important symbols/configuration: `BLKPG` ioctl number, top-level request struct `blkpg_ioctl_arg`, operation constants `BLKPG_ADD_PARTITION`/`DEL_PARTITION`/`RESIZE_PARTITION`, field-size constants `BLKPG_DEVNAMELTH`/`BLKPG_VOLNAMELTH`, and payload struct `blkpg_partition`.

Dependencies/integration: Includes `<linux/compiler.h>` and `<linux/ioctl.h>`; `blkpg_ioctl_arg` uses `void __user *data`, making this explicitly a userspace-pointer passing interface.

Risks: `long long` offsets/lengths are ABI-significant and require correct byte sizing across architectures. The comments say `devname` and `volname` are unused/ignored, so applications should not build behavior around them. Pointer-bearing ioctl structs need compat handling outside this header.

Study notes: Model it as a two-level ioctl: `blkpg_ioctl_arg` selects an operation and points at an operation-specific payload such as `blkpg_partition`.

## `sources/bpf-next/include/uapi/linux/blktrace_api.h`
Purpose: Public API for block-layer tracing: event categories/actions, trace record layouts, setup payloads, and trace-state constants.

Important symbols/configuration: Category enum `blktrace_cat`, action enum `blktrace_act`, notify enum `blktrace_notify`, composed action macros `BLK_TA_*`/`BLK_TN_*`, trace magic/version constants, record structs `blk_io_trace`, `blk_io_trace2`, remap payload `blk_io_trace_remap`, state constants, and user setup structs `blk_user_trace_setup`/`setup2`.

Dependencies/integration: Includes `<linux/types.h>`. This header bridges kernel trace producers and user-space trace consumers/parsers, with `blk_io_trace2` extending `action` to `__u64` and enlarging device-name capacity in setup2.

Risks: Versioned binary formats (`BLK_IO_TRACE_VERSION` vs `BLK_IO_TRACE2_VERSION`) require consumers to branch on header version. The mixed use of 16-bit and 64-bit action masks across setup structs is a compatibility hazard. Comments indicate cgroup IDs may be stored in trailing space, so parsers must not assume padding is meaningless.

Study notes: Focus on the split between category bits, low-level action IDs, and composed full action codes. `BLK_TC_SHIFT` and `BLK_TC_ACT()` are the glue.

## `sources/bpf-next/include/uapi/linux/blkzoned.h`
Purpose: UAPI for zoned block device reporting and management, including zone descriptors, report structures, range operations, and ioctl definitions.

Important symbols/configuration: Zone enums `blk_zone_type`, `blk_zone_cond`, report flag enum `blk_zone_report_flags`, fixed-size zone descriptor `struct blk_zone`, flexible report container `struct blk_zone_report`, range struct `blk_zone_range`, and ioctls `BLKREPORTZONE`, `BLKREPORTZONEV2`, `BLKRESETZONE`, `BLKOPENZONE`, `BLKCLOSEZONE`, `BLKFINISHZONE`, `BLKGETZONESZ`, `BLKGETNRZONES`.

Dependencies/integration: Includes types and ioctl headers. This is a binary control API for zoned block device aware tools, with `blk_zone` sized to 64 bytes to match external standards and future extensibility.

Risks: End users must distinguish deprecated `BLKREPORTZONE` from `BLKREPORTZONEV2`. The header contains self-alias macros like `#define BLK_ZONE_COND_ACTIVE BLK_ZONE_COND_ACTIVE` and `#define BLK_ZONE_REP_CACHED BLK_ZONE_REP_CACHED`, likely for preprocessor visibility, which look odd but are deliberate. Flexible-array report allocation must match `nr_zones`.

Study notes: Comments are unusually rich here and encode semantic rules: 512-byte sector units are always used, cached reports may collapse several concrete states into `BLK_ZONE_COND_ACTIVE`, and zone-operation ranges must be zone-aligned.
