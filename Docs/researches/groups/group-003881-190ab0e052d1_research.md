## `sources/bpf-next/include/uapi/linux/sockios.h`
Purpose: exports Linux socket `ioctl()` numbers and aliases for routing, interface management, ARP/RARP, bonding, bridge, timestamping, and protocol/device-private ranges. Key points: `SIOCGSTAMP*_NEW`/`SIOCGSTAMPNS*_NEW` plus compat-selecting `SIOCGSTAMP` macros depend on `<asm/bitsperlong.h>` and `<asm/sockios.h>`; integration is direct userspace/kernel ABI for networking tools. Risks/study: timestamp ioctl selection is libc-layout and word-size sensitive, many values are legacy/deprecated aliases, and numeric stability is ABI-critical.

## `sources/bpf-next/include/uapi/linux/sonet.h`
Purpose: SONET/SDH physical-layer userspace control ABI. Important symbols: packed `struct sonet_stats`, `_IOR/_IOWR/_IOW` commands like `SONET_GETSTAT`, `SONET_SETDIAG`, framing constants, and error-insertion flags; it implicitly relies on ATM ioctl constants/macros supplied elsewhere. Integration role: control/statistics channel for SONET PHY drivers. Risks/study: packed struct layout and external dependencies like `ATMIOC_PHYTYP`/`_IO*` must match exactly; the macro-generated field list is the main reusable pattern.

## `sources/bpf-next/include/uapi/linux/sonypi.h`
Purpose: VAIO Sony Programmable I/O userspace ABI for `/dev/sonypi`. Key content: large fixed event-code namespace, brightness/battery/bluetooth/fan/temp ioctls, and battery flag bits; depends on `<linux/types.h>` and ioctl macros from transitive includes. Integration: event readers and hardware-control utilities consume these constants directly. Risks/study: many events are marked obsolete but kept for ABI, and ioctl payload widths (`__u8`, `__u16`) must be honored exactly.

## `sources/bpf-next/include/uapi/linux/sound.h`
Purpose: tiny OSS-era header mapping sound device minor numbers under `/dev/*`. Important symbols are `SND_DEV_*` constants and the dependency on `<linux/fs.h>`. Integration role: device-node numbering compatibility for legacy audio userspace. Risks/study: this is purely numeric ABI, with obsolete/reserved slots intentionally preserved.

## `sources/bpf-next/include/uapi/linux/soundcard.h`
Purpose: primary OSS userspace ABI header covering sequencer, MIDI, DSP/audio, mixer, coprocessor, patch/sample upload, and convenience event-building macros. Important symbols: `SOUND_VERSION`, fallback `_SIO*` ioctl encoding layer, many structs (`patch_info`, `synth_info`, `audio_buf_info`, `mixer_info`, etc.), endian-dependent format aliases, and large macro suites for sequencing/MIDI event packing; depends on `<linux/ioctl.h>`, `<endian.h>`, `<linux/patchkey.h>`, and legacy userspace expectations. Integration role: complete control plane for OSS-compatible drivers and libraries. Risks/study: heavy macro/type-punning, flexible trailing arrays via `data[1]`, legacy/obsolete commands, and layout/endian assumptions make this a high-ABI-sensitivity header.

## `sources/bpf-next/include/uapi/linux/spi/spi.h`
Purpose: defines SPI mode/feature bit flags visible to userspace. Important symbols: `SPI_CPHA`, `SPI_CPOL`, `SPI_MODE_0..3`, extended bus-width and idle-state flags, and `SPI_MODE_USER_MASK`; depends on `<linux/const.h>` for `_BITUL()`. Integration role: shared bitfield vocabulary for spidev ioctls and other userspace SPI APIs. Risks/study: comments explicitly tie this mask to a kernel-side non-overlapping mask, so adding bits is ABI-sensitive and index ordering matters.

## `sources/bpf-next/include/uapi/linux/spi/spidev.h`
Purpose: spidev userspace `ioctl()` ABI. Key items: `struct spi_ioc_transfer`, `SPI_IOC_MESSAGE(N)`/`SPI_MSGSIZE(N)`, and mode/LSB/bits-per-word/max-speed ioctls, with dependencies on `<linux/types.h>`, `<linux/ioctl.h>`, and `<linux/spi/spi.h>`. Integration role: lets userspace submit one or more full/half-duplex SPI transfers with per-transfer overrides. Risks/study: struct is intentionally fixed-layout across 32/64-bit userspace via `__u64` pointers, `SPI_IOC_MESSAGE` size encoding can truncate to 0 if oversized, and callers should zero unused fields for forward compatibility.

## `sources/bpf-next/include/uapi/linux/stat.h`
Purpose: userspace file mode macros plus the `statx()` ABI. Important symbols: classic `S_IF*`/`S_IS*`/permission bits gated for non-glibc or old-glibc builds, `struct statx_timestamp`, `struct statx`, request mask bits `STATX_*`, and attribute flags `STATX_ATTR_*`; depends on `<linux/types.h>`. Integration role: newer extended file metadata interface with explicit capability masking and y2038-safe timestamps. Risks/study: `stx_mask` semantics are subtle, several fields are conditionally meaningful, and struct expansion is clearly planned via spare fields.

## `sources/bpf-next/include/uapi/linux/stddef.h`
Purpose: UAPI helper macros for struct layout and flexible-array declarations. Important symbols: `__struct_group()`, `__DECLARE_FLEX_ARRAY()`, stubbed `__counted_by*` annotations, and `__kernel_nonstring`; optional dependency on `<linux/compiler_types.h>` under `__KERNEL__`. Integration role: shared layout utilities used by exported structs needing anonymous/named mirrored groups or union-safe flexible arrays. Risks/study: C vs C++ behavior differs intentionally, and these macros affect ABI-visible layout despite looking like compile-time helpers.

## `sources/bpf-next/include/uapi/linux/stm.h`
Purpose: userspace interface for System Trace Module devices. Important symbols: `struct stp_policy_id` with flexible `id[]`, limits `STP_MASTER_MAX`/`STP_CHANNEL_MAX`, and ioctls `STP_POLICY_ID_SET/GET` and `STP_SET_OPTIONS`; depends on `<linux/types.h>`. Integration role: allocates/query trace master/channel assignments and device options. Risks/study: caller-computed `size` is part of the ABI contract, flexible payload sizing must be exact, and reserved fields signal future extensibility.

## `sources/bpf-next/include/uapi/linux/string.h`
Purpose: deliberately routes userspace to libc `string.h` while avoiding kernel-string leakage. Dependency is just `<string.h>` when not building the kernel. Integration role: compatibility shim for UAPI includes that mention `<linux/string.h>`. Risks/study: minimal logic, but it matters for include hygiene.

## `sources/bpf-next/include/uapi/linux/sunrpc/debug.h`
Purpose: exports SUNRPC/NFS debug bitmasks and sysctl enum ids. Important symbols: `RPCDBG_*`, `RPCDBG_ALL`, and `CTL_*DEBUG` enum values used under the sunrpc sysctl subtree. Integration role: userspace tools can read/set module debug masks via sysctl interfaces. Risks/study: all values are stable control-plane ABI; the comments tie them to dynamic sysctl registration.

## `sources/bpf-next/include/uapi/linux/surface_aggregator/cdev.h`
Purpose: SSAM EC direct-access misc-device ABI for debugging/development. Important symbols: request flags enum, packed request/notifier/event descriptor structs, flexible `struct ssam_cdev_event`, and ioctls for request submission, notifier register/unregister, and event enable/disable; depends on `<linux/ioctl.h>` and `<linux/types.h>`. Integration role: low-level userspace bridge to Surface System Aggregator messaging/events. Risks/study: packed nested structs plus `__u64` userspace pointers make layout exactness critical, and request flags encode semantic constraints (`HAS_RESPONSE` vs `UNSEQUENCED`).

## `sources/bpf-next/include/uapi/linux/surface_aggregator/dtx.h`
Purpose: userspace control/event ABI for Surface Book detachment (DTX). Important symbols: categorized status/error encoding macros, device/base/latch state constants, event structs/enums, `struct sdtx_base_info`, and latch/event/query ioctls; depends on `<linux/ioctl.h>` and `<linux/types.h>`. Integration role: user-space orchestrates detach workflows and reads asynchronous events from the misc device. Risks/study: status values mix category and code in one field, parsers must handle unknown event codes gracefully, and packed structs freeze wire layout.

## `sources/bpf-next/include/uapi/linux/suspend_ioctls.h`
Purpose: hibernation snapshot/resume control ABI. Important symbols: packed `struct resume_swap_area`, `SNAPSHOT_*` ioctl set, and `SNAPSHOT_IOC_MAXNR`; depends on `<linux/types.h>`. Integration role: userspace power-management tools coordinate snapshot freeze, image sizing, swap-area setup, restore, and power-off. Risks/study: uses `__kernel_loff_t` and packed layout for cross-arch ABI; ioctl numbering must remain fixed.

## `sources/bpf-next/include/uapi/linux/swab.h`
Purpose: byte/word swap helpers exported to userspace and shared headers. Important symbols: constant-foldable `___constant_*` macros, inline fallback functions, `__swab*`/`__swah*` pointer and in-place variants, and arch hooks from `<asm/swab.h>`/`<asm/bitsperlong.h>`; depends on `<linux/types.h>` and `<linux/stddef.h>`. Integration role: low-level endian conversion layer that optimizes constants while allowing arch overrides. Risks/study: builtins vs arch helpers vs fallback paths differ, pointer variants assume natural alignment, and `__BITS_PER_LONG` changes `__swab(unsigned long)` behavior.

## `sources/bpf-next/include/uapi/linux/switchtec_ioctl.h`
Purpose: userspace ioctl ABI for Microsemi Switchtec PCIe switches. Important symbols: flash partition ids, flash/event info structs, legacy vs current event-summary layouts, event ids/flags, `switchtec_ioctl_event_ctl`, PFF/port mapping struct, and six ioctls for flash/event/port queries; depends on `<linux/types.h>`. Integration role: management utilities inspect firmware partitions and event state and map partitions/PFFs to ports. Risks/study: there is an explicit legacy struct sharing the same ioctl number, partition counts vary by hardware generation, and event flags reserve upper bits.

## `sources/bpf-next/include/uapi/linux/sync_file.h`
Purpose: sync fence/sync_file userspace ABI. Important symbols: `sync_merge_data`, `sync_fence_info`, `sync_file_info`, `sync_set_deadline`, and ioctls `SYNC_IOC_MERGE`, `SYNC_IOC_FILE_INFO`, `SYNC_IOC_SET_DEADLINE`; depends on `<linux/ioctl.h>` and `<linux/types.h>`. Integration role: graphics/media userspace can merge fences, introspect component fences, and provide deadline hints. Risks/study: structs use fixed 64-bit alignment/padding fields that must stay zeroed, and the comments note burned ioctl numbers from an earlier API change.

## `sources/bpf-next/include/uapi/linux/synclink.h`
Purpose: extensive userspace ABI for SyncLink multiprotocol serial adapters. Important symbols: bit masks, HDLC/async mode constants, `MGSL_PARAMS`, counters (`mgsl_icount`), GPIO/event structs, and many `MGSL_IOC*` private ioctls; depends on `<linux/types.h>`. Integration role: line-discipline/configuration/control surface for async, HDLC, and related serial modes. Risks/study: this is legacy hardware ABI with many magic constants, mixed-width fields, and mode-dependent semantics; callers must match exact structure layouts and value ranges.

## `sources/bpf-next/include/uapi/linux/sysctl.h`
Purpose: binary sysctl interface definitions and the global numeric namespace for legacy sysctl paths. Important symbols: `struct __sysctl_args`, top-level `CTL_*` enums, and huge sub-enum trees for kernel/vm/net/fs/dev/abi and protocol-specific tunables; depends on `<linux/const.h>`, `<linux/types.h>`, and `<linux/compiler.h>`. Integration role: stable numeric ABI for the deprecated `sysctl()` syscall and some tooling assumptions. Risks/study: comments explicitly forbid renumbering; many entries are obsolete placeholders preserved solely for ABI compatibility.

## `sources/bpf-next/include/uapi/linux/sysinfo.h`
Purpose: ABI for the `sysinfo` syscall result. Important symbols: `SI_LOAD_SHIFT` and `struct sysinfo` with uptime, load averages, RAM/swap counts, process count, highmem stats, `mem_unit`, and trailing padding; depends on `<linux/types.h>`. Integration role: coarse system-memory/load snapshot for libc and system tools. Risks/study: field widths are architecture types, `_f` padding is legacy-libc driven, and values may need scaling by `mem_unit`.

## `sources/bpf-next/include/uapi/linux/target_core_user.h`
Purpose: shared userspace/kernel ABI for TCMU ring-based SCSI command delivery. Important symbols: ring design comments, `tcmu_mailbox`, opcode helpers on `len_op`, packed `tcmu_cmd_entry`/`tcmu_tmr_entry`, capability flags, and generic-netlink command/attribute enums; depends on `<linux/types.h>`, `<linux/uio.h>`, and `__DECLARE_FLEX_ARRAY` from included UAPI headers. Integration role: user-space storage backends mmap the mailbox/ring/data region, process SCSI and TMR entries, and coordinate with kernel via UIO/genl. Risks/study: packed/flexible layout is central, command completion updates ring tail in shared memory, and low opcode bits are multiplexed with aligned lengths.

## `sources/bpf-next/include/uapi/linux/taskstats.h`
Purpose: versioned per-task accounting and delay-statistics ABI over generic netlink. Important symbols: `TASKSTATS_VERSION 17`, large append-only `struct taskstats`, command/type/attribute enums, and `TASKSTATS_GENL_NAME/VERSION`; depends on `<linux/types.h>` and `<linux/time_types.h>`. Integration role: kernel reports task exit/live statistics, including CPU, I/O, memory, context switches, and delay maxima/timestamps. Risks/study: versioning and 64-bit alignment rules are explicit, many fields are only meaningful when specific accounting is enabled, and consumers must tolerate newer tail fields.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_bpf.h`
Purpose: traffic-control BPF action netlink ABI. Key items: `struct tc_act_bpf { tc_gen; }`, `TCA_ACT_BPF_*` attribute enum for parms/fd/name/tag/id, and dependency on `<linux/pkt_cls.h>`. Integration role: `tc` and netlink clients attach BPF actions via these attributes. Risks/study: ABI is attribute-driven and append-only; actual program semantics live outside this header.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_connmark.h`
Purpose: tc action ABI for copying conntrack mark into skb metadata. Important symbols: `struct tc_connmark` with `tc_gen` plus `zone`, `TCA_CONNMARK_*` attributes, and dependencies on `<linux/types.h>`/`<linux/pkt_cls.h>`. Integration role: netlink payload for tc action instances. Risks/study: zone width is fixed `__u16`; attribute numbering stability matters.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_csum.h`
Purpose: tc checksum-update action ABI. Important symbols: `TCA_CSUM_*` attrs, `TCA_CSUM_UPDATE_FLAG_*` bitmask selecting which headers to recompute, and `struct tc_csum { tc_gen; __u32 update_flags; }`; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: userspace declares per-packet checksum repair actions. Risks/study: update flags are combinable bitmasks and the meaning is protocol-specific.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_ct.h`
Purpose: tc conntrack action ABI. Important symbols: `TCA_CT_*` attrs for zone, mark, labels, NAT IPv4/IPv6 ranges, ports, helper metadata, action bits `TCA_CT_ACT_*`, and empty `struct tc_ct { tc_gen; }`; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: netlink schema for tc-based conntrack commit/clear/NAT/helper operations. Risks/study: attribute types are heterogeneous and partly endian-qualified in comments; enum growth must be append-only.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_ctinfo.h`
Purpose: tc action ABI for extracting conntrack-derived DSCP/mark info. Important symbols: empty `struct tc_ctinfo`, `TCA_CTINFO_*` attrs covering action, zone, masks, and stats counters; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: userspace configures conntrack-to-skb metadata transfer through netlink. Risks/study: semantics live in mask/stat attributes, so readers should map each attr carefully.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_defact.h`
Purpose: generic “default action” tc action ABI, typically used for BPF direct-action plumbing. Important symbols: `struct tc_defact { tc_gen; }` and `TCA_DEF_*` attrs including optional `DATA`; depends on `<linux/pkt_cls.h>`. Integration role: minimal netlink envelope for generic action instances. Risks/study: behavior is mostly defined elsewhere; this header is thin ABI glue.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_gact.h`
Purpose: generic tc action ABI, including probabilistic behavior. Important symbols: `struct tc_gact`, `struct tc_gact_p` with probability type/value/action, `PGACT_*`, and `TCA_GACT_*` attrs; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: netlink schema for drop/continue/etc. actions with optional probabilistic execution. Risks/study: `paction` meaning comes from generic tc action space, and probabilistic modes are limited to defined enum values.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_gate.h`
Purpose: tc gate action ABI for time-aware scheduling. Important symbols: `struct tc_gate`, nested entry-list attribute enums (`TCA_GATE_ENTRY_*`, `TCA_GATE_ONE_ENTRY_*`), and top-level attrs for base/cycle time, flags, priority, and clockid; depends on `<linux/pkt_cls.h>`. Integration role: netlink encoding for gate control lists used by time-sensitive networking features. Risks/study: nested attribute structure is the main complexity; timing units/clock source are carried out-of-band by attr meaning.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_ife.h`
Purpose: tc IFE encode/decode action ABI. Important symbols: `IFE_ENCODE`/`IFE_DECODE`, `struct tc_ife` with flags, and attrs for DMAC/SMAC/type/metadata list; depends on `<linux/types.h>`, `<linux/pkt_cls.h>`, and `<linux/ife.h>`. Integration role: netlink representation for In-situ Flow Information encapsulation/decapsulation. Risks/study: encode/decode flags are mutually exclusive by comment, and metadata semantics depend on external IFE definitions.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_mirred.h`
Purpose: tc mirror/redirect action ABI. Important symbols: `TCA_*_REDIR/MIRROR` action codes, `struct tc_mirred` with `eaction` and `ifindex`, and attrs including optional `BLOCKID`; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: userspace requests packet clone/redirect to ingress/egress or block targets. Risks/study: action code interpretation is numeric and fixed; wrong `ifindex`/block selection changes forwarding behavior directly.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_mpls.h`
Purpose: tc MPLS action ABI. Important symbols: action codes `POP/PUSH/MODIFY/DEC_TTL/MAC_PUSH`, `struct tc_mpls`, and attrs for protocol, label, TC, TTL, and BOS; depends on `<linux/pkt_cls.h>`. Integration role: netlink schema for rewriting or removing/adding MPLS headers. Risks/study: comments constrain field widths logically (20-bit label, 3-bit TC, nonzero TTL) even though attrs use larger scalar types.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_nat.h`
Purpose: tc stateless IPv4 NAT action ABI. Important symbols: `TCA_NAT_*` attrs, `TCA_NAT_FLAG_EGRESS`, and `struct tc_nat` containing old/new/mask addresses and flags; depends on `<linux/pkt_cls.h>` and `<linux/types.h>`. Integration role: userspace configures per-packet address translation in tc. Risks/study: fields are explicitly `__be32`, so endian correctness matters; this header exposes only IPv4 address rewriting.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_pedit.h`
Purpose: tc packet-editor action ABI. Important symbols: attribute enums for legacy and extended key formats, header-type and command enums, `struct tc_pedit_key`, and flexible-array `struct tc_pedit_sel` annotated with `__counted_by(nkeys)`; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: netlink clients describe masked field edits relative to protocol headers. Risks/study: legacy “network” header type is preserved for compatibility, and flexible key arrays plus offsets/shifts make parser correctness important.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_sample.h`
Purpose: tc sampling action ABI. Important symbols: empty `struct tc_sample`, attrs for rate, truncation size, and psample group, with dependencies on `<linux/types.h>`, `<linux/pkt_cls.h>`, and `<linux/if_ether.h>`. Integration role: userspace configures packet sampling/export via netlink. Risks/study: actual sampling behavior comes from attribute values; header is minimal.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_skbedit.h`
Purpose: tc skb metadata editing action ABI. Important symbols: `SKBEDIT_F_*` flags, empty `struct tc_skbedit`, and attrs for priority, queue mapping, mark, packet type, mask, flags, and max queue mapping; depends on `<linux/pkt_cls.h>`. Integration role: userspace requests direct skb field mutation via netlink. Risks/study: flag/attr combinations determine validity; this is pure control-plane schema.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_skbmod.h`
Purpose: tc skb L2 modification action ABI. Important symbols: `SKBMOD_F_*` bitmask, `struct tc_skbmod { tc_gen; __u64 flags; }`, and attrs for DMAC/SMAC/ETYPE; depends on `<linux/pkt_cls.h>`. Integration role: userspace specifies Ethernet header changes through tc. Risks/study: 64-bit flags leave room for extension; attribute presence and flags must stay consistent.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_tunnel_key.h`
Purpose: tc tunnel-key set/release action ABI. Important symbols: `TCA_TUNNEL_KEY_ACT_*`, `struct tc_tunnel_key`, top-level encapsulation attrs (IPv4/IPv6 src/dst, key id, dst port, TOS, TTL, no-frag), and nested option attr trees for Geneve/VXLAN/ERSPAN; depends on `<linux/pkt_cls.h>`. Integration role: netlink schema for populating tunnel metadata before encapsulation or clearing it after decap. Risks/study: nested attribute parsing is central, and endian expectations are called out in comments.

## `sources/bpf-next/include/uapi/linux/tc_act/tc_vlan.h`
Purpose: tc VLAN push/pop/modify action ABI. Important symbols: action codes including Ethernet push/pop variants, `struct tc_vlan`, and attrs for VLAN id/protocol/priority and pushed Ethernet src/dst; depends on `<linux/pkt_cls.h>`. Integration role: netlink payload for L2 tag manipulation. Risks/study: semantics differ across push/pop/modify modes, so attr validity is action-dependent.

## `sources/bpf-next/include/uapi/linux/tc_ematch/tc_em_cmp.h`
Purpose: tc ematch compare-expression ABI. Important symbols: `struct tcf_em_cmp` with bitfields for alignment/flags/layer/operator, alignment enum values, and `TCF_EM_CMP_TRANS`; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: serialized match predicate inside tc ematch trees. Risks/study: packed bitfield layout is ABI-visible and layer/operator meanings are external.

## `sources/bpf-next/include/uapi/linux/tc_ematch/tc_em_ipt.h`
Purpose: tc ematch wrapper for iptables match modules. Important symbols: `TCA_EM_IPT_*` attr enum for hook, match name/revision, nfproto, and match data; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: netlink schema embedding xtables-style matches in tc classifiers. Risks/study: attr payload interpretation is delegated to named match modules.

## `sources/bpf-next/include/uapi/linux/tc_ematch/tc_em_meta.h`
Purpose: tc ematch metadata comparison ABI. Important symbols: `TCA_EM_META_*` attrs, `tcf_meta_val`/`tcf_meta_hdr`, type/id extraction macros, type enums, and long metadata-id enum covering skb/socket properties; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: lets tc match on packet/socket metadata rather than raw bytes. Risks/study: `kind` encodes both type and id, and the enum already contains reserved/unimplemented ids that still shape ABI.

## `sources/bpf-next/include/uapi/linux/tc_ematch/tc_em_nbyte.h`
Purpose: tc ematch raw-byte matcher ABI. Important symbols: `struct tcf_em_nbyte` with offset, bitfield length, and layer selector; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: simple serialized instruction for fixed-length byte comparisons. Risks/study: bitfield packing and layer-relative offsets are the main correctness points.

## `sources/bpf-next/include/uapi/linux/tc_ematch/tc_em_text.h`
Purpose: tc ematch text/pattern matcher ABI. Important symbols: `TC_EM_TEXT_ALGOSIZ` and `struct tcf_em_text` holding algorithm name, offset bounds, pattern length, and layer selectors; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: userspace picks a text-search algorithm and byte window for payload matching. Risks/study: algorithm name length is fixed at 16 bytes and bounds/layers drive interpretation.

## `sources/bpf-next/include/uapi/linux/tcp.h`
Purpose: major TCP userspace ABI header. Important symbols: wire `struct tcphdr` and `tcp_flag_word()` accessors, flag constants, socket options (`TCP_*`), repair structs, `tcp_info`, netlink attrs for timestamping stats, MD5/AO authentication structs, and zerocopy receive struct; depends on `<linux/types.h>`, `<asm/byteorder.h>`, and `<linux/socket.h>`. Integration role: shared vocabulary for TCP sockets, introspection, repair, authentication, and protocol-level tooling. Risks/study: header bitfields depend on endian defines, `tcp_info` is append-only and dense, and several structs use exact padding/alignment for getsockopt/setsockopt ABI.

## `sources/bpf-next/include/uapi/linux/tcp_metrics.h`
Purpose: generic-netlink ABI for cached TCP metrics. Important symbols: family name/version, metric-index enum, attr enums for metrics/addresses/fast-open data, and get/delete command enums; depends on `<linux/types.h>`. Integration role: userspace inspects or removes per-destination TCP metric cache entries. Risks/study: one metric attribute name has the historical typo `REODERING`, which is ABI-visible and cannot be “fixed” numerically.

## `sources/bpf-next/include/uapi/linux/tdx-guest.h`
Purpose: ioctl ABI for Intel TDX guest attestation report retrieval. Important symbols: fixed report/reportdata lengths, `struct tdx_report_req`, and `TDX_CMD_GET_REPORT0`; depends on `<linux/ioctl.h>` and `<linux/types.h>`. Integration role: userspace passes nonce-like report data and receives a 1024-byte TDREPORT buffer. Risks/study: buffer sizes are fixed by the TDCALL interface, so callers must treat them as exact protocol constants.

## `sources/bpf-next/include/uapi/linux/tee.h`
Purpose: generic userspace ABI for TEE drivers, including sessions, invocation, supplicant calls, shared memory, and object references. Important symbols: version/shared-memory/ioctl structs, param attribute type system (`VALUE`, `MEMREF`, `UBUF`, `OBJREF`, `META`), session/invoke/cancel/close/supplicant ioctls, and capability/login constants; depends on `<linux/ioctl.h>` and `<linux/types.h>`. Integration role: common control plane used by OP-TEE and other TEE implementations while leaving command payload semantics to each protocol. Risks/study: variable-sized ioctl buffers with trailing parameter arrays require exact sizing, many fields are in/out, and shared-memory IDs/null sentinels are part of the ABI contract.

## `sources/bpf-next/include/uapi/linux/termios.h`
Purpose: thin UAPI forwarding header for terminal I/O types/config. It only includes `<linux/types.h>` and `<asm/termios.h>`, so its integration role is to expose arch-specific termios layout through a stable include path. Risks/study: real ABI content is architecture-defined in the asm header.

## `sources/bpf-next/include/uapi/linux/thermal.h`
Purpose: generic-netlink userspace ABI for thermal zones, cooling devices, trips, CPU capability, and thresholds. Important symbols: basic enums for device mode/trip type, family/group names, large attr/event/cmd enums, and direction flags `THERMAL_THRESHOLD_WAY_*`. Integration role: userspace monitors and queries thermal topology/state via netlink multicast and commands. Risks/study: event/attribute sets are extensible and largely ID-based; threshold notifications add another layer of state beyond classic trip points.

## `sources/bpf-next/include/uapi/linux/thp7312.h`
Purpose: V4L2 control ID exports for the THine THP7312 device. Important symbols: four `V4L2_CID_THP7312_*` control IDs derived from `V4L2_CID_USER_THP7312_BASE`, depending on `<linux/v4l2-controls.h>`. Integration role: userspace camera controls use these IDs with standard V4L2 APIs. Risks/study: only numeric control IDs live here; semantics depend on driver documentation/implementation.

## `sources/bpf-next/include/uapi/linux/time.h`
Purpose: legacy/public time-related type and clock-id definitions. Important symbols: userspace `timespec`/`timeval`/`itimerspec`/`itimerval`, `struct timezone`, `ITIMER_*`, `CLOCK_*` ids including `CLOCK_AUX` range, and `TIMER_ABSTIME`; depends on `<linux/types.h>` and `<linux/time_types.h>`. Integration role: classic userspace time ABI and identifiers shared across syscalls and other headers. Risks/study: this header mixes old time32-facing structs with newer ids, so y2038-safe code often needs the `time_types.h` alternatives.

## `sources/bpf-next/include/uapi/linux/time_types.h`
Purpose: canonical kernel-exported time structure definitions, especially y2038-safe ones. Important symbols: `__kernel_timespec`, `__kernel_itimerspec`, legacy `__kernel_old_*` timeval/timespec/itimerval`, and `__kernel_sock_timeval`; depends on `<linux/types.h>`. Integration role: lower-level building block for other UAPI headers that need explicit old/new time layouts. Risks/study: comments explicitly discourage new users of legacy timeval structures.

## `sources/bpf-next/include/uapi/linux/timerfd.h`
Purpose: timerfd userspace constants. Important symbols: `TFD_TIMER_ABSTIME`, `TFD_TIMER_CANCEL_ON_SET`, `TFD_CLOEXEC`, `TFD_NONBLOCK`, and `TFD_IOC_SET_TICKS`; depends on `<linux/types.h>`, `<linux/fcntl.h>`, and `<linux/ioctl.h>`. Integration role: configures timerfd creation flags and one timerfd-specific ioctl. Risks/study: comments warn about flag-space collisions with `O_*`, so new flags must coordinate with asm-generic fcntl definitions.

## `sources/bpf-next/include/uapi/linux/times.h`
Purpose: exports `struct tms` for the `times()` syscall. It depends on `<linux/types.h>` and contains four `__kernel_clock_t` accumulators for user/system time of the process and waited-for children. Risks/study: very small but strictly ABI-bound.

## `sources/bpf-next/include/uapi/linux/timex.h`
Purpose: NTP/clock-discipline userspace ABI. Important symbols: legacy `struct timex`, y2038-safe `struct __kernel_timex`, adjustment mode bits `ADJ_*`, status bits `STA_*`, and clock state codes `TIME_*`; depends on `<linux/time.h>`. Integration role: `adjtimex`/`clock_adjtime` consumers tune PLL/FLL behavior, leap seconds, and PPS discipline while reading clock status. Risks/study: this header mixes read/write vs read-only fields in one struct, exposes both old and new layouts, and many bit meanings are protocol- and daemon-sensitive.

## `sources/bpf-next/include/uapi/linux/tiocl.h`
Purpose: console line-discipline helper constants for `TIOCL*` controls. Important symbols: selection operation constants, `struct tiocl_selection`, and additional console blanking/message-redirection/query codes. Integration role: tty/console tools can set/get selection, mouse reporting, blanking, and message routing through `ioctl()`. Risks/study: many commands are value-in-type or legacy VT-specific controls; the ABI is numeric and old.

## `sources/bpf-next/include/uapi/linux/tipc.h`
Purpose: TIPC socket-layer userspace ABI. Important symbols: socket/service/range address structs, `sockaddr_tipc`, service types/scopes, subscription/event structs, socket options, group API, bearer/link ioctl structs, AEAD key helper, and deprecated address macros/functions; depends on `<linux/types.h>` and `<linux/sockios.h>`. Integration role: full addressing, subscription, socket-option, and auxiliary ioctl vocabulary for TIPC applications. Risks/study: modern and deprecated address models coexist, several structs are embedded in ancillary data or ioctl payloads, and helper macros/functions encode address bitfields directly.

## `sources/bpf-next/include/uapi/linux/tipc_config.h`
Purpose: TIPC configuration-management message ABI over generic netlink or TIPC sockets. Important symbols: public/protected/private command ids, TLV type ids, link parameter limits, config structs (`tipc_node_info`, `tipc_link_info`, `tipc_bearer_config`, `tipc_link_config`, `tipc_name_table_query`), TLV helper macros/functions, and config message headers (`tipc_genlmsghdr`, `tipc_cfg_msg_hdr`); depends on `<linux/types.h>`, `<linux/string.h>`, `<linux/tipc.h>`, and `<asm/byteorder.h>`. Integration role: userspace tools build TLV-encoded requests and parse replies for topology, bearer/link config, stats, and name-table introspection. Risks/study: byte order and 4-byte TLV alignment are explicit wire-format rules, error reporting is encoded as special TLVs, and many command ids are preserved as obsolete placeholders.
