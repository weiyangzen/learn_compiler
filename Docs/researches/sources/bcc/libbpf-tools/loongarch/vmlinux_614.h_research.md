# Research: sources/bcc/libbpf-tools/loongarch/vmlinux_614.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`
Chunk count: 15

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux_614.h/chunk-2ca0bbf6dbf9-00001-of-00015_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux_614.h/chunk-2ca0bbf6dbf9-00002-of-00015_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux_614.h/chunk-2ca0bbf6dbf9-00003-of-00015_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux_614.h/chunk-2ca0bbf6dbf9-00004-of-00015_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux_614.h/chunk-2ca0bbf6dbf9-00005-of-00015_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux_614.h/chunk-2ca0bbf6dbf9-00006-of-00015_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux_614.h/chunk-2ca0bbf6dbf9-00007-of-00015_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux_614.h/chunk-2ca0bbf6dbf9-00008-of-00015_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux_614.h/chunk-2ca0bbf6dbf9-00009-of-00015_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux_614.h/chunk-2ca0bbf6dbf9-00010-of-00015_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux_614.h/chunk-2ca0bbf6dbf9-00011-of-00015_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux_614.h/chunk-2ca0bbf6dbf9-00012-of-00015_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux_614.h/chunk-2ca0bbf6dbf9-00013-of-00015_research.md` |
| 14 | 3407872-3670016 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux_614.h/chunk-2ca0bbf6dbf9-00014-of-00015_research.md` |
| 15 | 3670016-3706101 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux_614.h/chunk-2ca0bbf6dbf9-00015-of-00015_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-2ca0bbf6dbf9-00001-of-00015`

**`sources/bcc/libbpf-tools/loongarch/vmlinux_614.h` (partial chunk)**

**Purpose**
This is a generated kernel ABI description header for LoongArch BPF/libbpf tooling. In this chunk it acts mainly as a giant constant catalog: anonymous `enum`s, typed `enum`s, and a few compiler-facing macros that let BPF programs compile against kernel-exposed layouts and numeric interfaces without including live kernel headers.

**Important symbols / configuration**
- Header guard: `__VMLINUX_H__`.
- CO-RE support toggle:
  - `#pragma clang attribute push(... preserve_access_index ...)`
  - gated by `BPF_NO_PRESERVE_ACCESS_INDEX`.
- BPF helper annotations:
  - `__ksym` places symbols in `.ksyms`.
  - `__weak` marks weak symbols.
  - `__bpf_fastcall` uses `__attribute__((bpf_fastcall))` when supported.
- The bulk of the file is anonymous enums defining kernel ABI constants across many subsystems:
  - BPF/BTF: `BPF_*`, `BTF_*`, `__ctx_convertBPF_PROG_TYPE_*`
  - netlink/networking: `IFLA_*`, `RTM_*`, `NDA_*`, `ETHTOOL_*`, `XDP_*`, `TCP_*`, `UDP_*`
  - storage/block/filesystems: `AHCI_*`, `ATA_*`, `NVME_*`, `BTRFS_*`, `EXT4_*`, `XFS_*`
  - tracing/IRQ/scheduler/MM: `TRACE_*`, `IRQ_*`, `__SCHED_FEAT_*`, `___GFP_*`
  - audio/codec and platform-specific enums: `ALC*`, `STAC_*`, `SNDRV_*`
- Typed enums also appear for imported library/kernel internals, e.g. `BIT_DStream_status`, `ZSTD_*`, `EFI_*`, `acpi_*`, `e1000_*`.

**Dependencies**
- Relies on Clang-specific attributes and BPF compilation conventions.
- No visible `#include`s in this chunk; it is effectively self-contained generated C source.
- Semantically depends on matching kernel BTF/UAPI values from the kernel version/arch it was generated from.

**Integration role**
This header is the architecture-specific contract layer for `bcc/libbpf-tools` on LoongArch. BPF programs and supporting userspace code can include it to reference kernel enums/flags/types in a way compatible with libbpf CO-RE and with the target kernel’s BTF-derived definitions.

**Risks**
- Version skew is the main risk: if the running kernel does not match the generated header closely enough, constants may remain numerically correct while behavior or field availability diverges.
- Because this is generated and enormous, edits should not be made manually; regeneration is safer than patching.
- The chunk is only a partial view and ends mid-token, so it is not sufficient to validate the full header’s syntactic completeness or later struct/type definitions.
- Anonymous enums place names in the global namespace; consumers must avoid conflicting identifiers.

**Study notes**
- Treat this file as generated ABI data, not hand-maintained logic.
- For BPF work, the most relevant visible pieces are the `preserve_access_index` setup and the `BPF_*`/`BTF_*` constant families.
- For subsystem-specific tracing tools, search this header for the target family (`NVME_`, `IFLA_`, `ETHTOOL_`, `EXT4_`, etc.) rather than reading sequentially.
- If behavior looks wrong, compare against the kernel/BTF used to generate this file rather than debugging the header as handwritten code.

### Chunk 2: `chunk-2ca0bbf6dbf9-00002-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

This chunk is part of a generated kernel-type header for the LoongArch `libbpf-tools` target. The visible content is almost entirely `enum` definitions plus a few typedef aliases, so its role is not implementing behavior but freezing kernel-visible symbolic constants for compilation against a specific kernel/BTF snapshot.

Purpose:
It exposes numeric IDs, flags, states, and protocol constants from many kernel subsystems. In this chunk, the strongest concentration is around BPF/BTF (`bpf_func_id`, `bpf_attach_type`, `bpf_cmd`, `bpf_map_type`, `bpf_prog_type`, `bpf_reg_type`, `bpf_return_type`, `btf_*`), but it also includes large ABI-facing constant sets for ACPI, block layer, DRM, ethtool, netdev/netfilter, NFS, NVMe, Infiniband, io_uring, filesystems, and LoongArch-specific architecture/display/TLB enums.

Important symbols/configuration:
- BPF interface surface:
  `enum bpf_func_id`, `bpf_cmd`, `bpf_attach_type`, `bpf_map_type`, `bpf_prog_type`, `bpf_link_type`, `bpf_reg_type`, `bpf_arg_type`, `bpf_return_type`, `bpf_type_flag`, `bpf_core_relo_kind`.
  These are the most integration-critical definitions in this chunk because libbpf and BPF programs consume them directly as stable UAPI-like values.
- BTF metadata surface:
  `btf_arg_tag`, `btf_field_type`, `btf_func_linkage`, `btf_kfunc_hook`.
  These matter for kfunc/kptr/list/rbtree/workqueue-aware verifier interactions.
- LoongArch-specific constants:
  `loongarch_gpr`, `loongarch_regset`, `invtlb_ops`, `fixed_addresses`, `cpu_type_enum`, `lsdc_*`, `loongson_*`.
  These identify architecture ABI, register numbering, TLB invalidation operations, and platform/display details specific to this target header.
- Typed enum-width hints:
  several enums use `__attribute__((mode(byte)))` such as `blk_integrity_checksum`, `btrfs_delayed_ref_action`, `fc_eof`, `fc_sof`, `fscache_cookie_state`. Those width constraints are ABI-relevant and should not be treated as plain host-sized enums in hand-written replacements.
- Alias typedefs:
  `typedef ZSTD_ErrorCode zstd_error_code;`, `typedef enum gro_result gro_result_t;`, `typedef enum irqreturn irqreturn_t;`, `typedef enum netdev_tx netdev_tx_t;`.
  These show the header is also serving as a compatibility/type bridge, not just a bag of constants.

Dependencies:
- This chunk depends on declarations outside the visible slice, e.g. `ZSTD_ErrorCode`.
- Its values mirror kernel source/BTF state; it is tightly coupled to the exact kernel version encoded by the filename (`vmlinux_614.h`).
- Downstream users are likely BPF C programs and loaders that include this header instead of pulling live kernel headers.

Integration role:
- Acts as an architecture-specific compile-time contract between BPF/libbpf tooling and kernel data/types.
- Supplies enum values needed for verifier interactions, helper IDs, attach mode selection, netdev/XDP/BTF operations, and subsystem-specific tracing/inspection.
- Because it spans many subsystems, it likely supports multiple libbpf tools from a single generated header rather than one tool-specific API surface.

Risks:
- Version drift is the main risk: enum membership and numeric assignments must match the kernel/BTF snapshot exactly.
- Duplicate/suffixed enum names like `___2`/`___3` indicate generator conflict resolution; these are easy to misuse manually because the suffixes are mechanical, not semantic.
- The file is not human-maintained in any practical sense; manual edits would be fragile and likely overwritten by regeneration.
- Some values are bitmasks, some are ordinals, some are protocol opcodes, and some are sentinel/error codes; treating them uniformly is unsafe.
- Width-sensitive enums with `mode(byte)` are especially risky for FFI, serialization, or assumptions about `sizeof(enum)`.

Study notes:
- Read this as generated ABI data, not authored logic.
- For BPF work, focus first on the `bpf_*` and `btf_*` blocks; they are the most immediately actionable definitions in this slice.
- For architecture work, `loongarch_gpr`, `loongarch_regset`, and `invtlb_ops` are the clearest LoongArch-specific anchors.
- The broad subsystem spread suggests this header is intended to make CO-RE/libbpf tools self-sufficient across kernel feature areas, even though this chunk itself contains no executable code.

### Chunk 3: `chunk-2ca0bbf6dbf9-00003-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

This chunk is a generated kernel type/ABI header, not handwritten library logic. Its purpose is to expose LoongArch kernel enums, typedefs, forward declarations, and struct layouts so `bcc/libbpf-tools` BPF code can compile against real kernel BTF-derived layouts for CO-RE-style field access and trace decoding.

Important visible symbols are broad and ABI-oriented:
- Arch/kernel basics: `enum page_size_enum { __PAGE_SIZE = 16384 }`, `enum perf_event_loongarch_regs`, `enum vvar_pages`, endian and fixed-width aliases like `__u{8,16,32,64}`, `__le*`, `__be*`, `dma_addr_t`, `phys_addr_t`.
- Tracing/perf/network/block enums heavily relevant to observability tools: `perf_event_*`, `req_op`, `req_flag_bits`, `skb_drop_reason`, `xdp_action`, `sock_type`, `tcp_conntrack`, `tc_setup_type`, `trace_type`, `trace_iterator_flags`.
- Core kernel object layouts likely useful to probes: `struct device`, `struct Scsi_Host`, `struct Qdisc`, `struct work_struct`, `struct delayed_work`, `struct mutex`, `struct completion`, `struct list_head`.
- Storage/HBA driver ABI blobs are prominent here: MegaRAID/MegaRAID Fusion/MPT3SAS request, reply, RAID map, inquiry, mailbox, and adapter structs such as `adapter_t`, `mraid_device_t`, `struct MPT3SAS_ADAPTER`, `struct MR_DRV_RAID_MAP`, `struct MPI2_RAID_SCSI_IO_REQUEST`.
- Compression/library internals are also mirrored: `ZSTD_*`, `HUF_*`, `FSE_*`, `LZ4_streamDecode_t`, which suggests probes may inspect in-kernel compression paths too.

Dependencies are purely structural in this excerpt: many forward declarations (`struct pci_dev`, `struct scsi_cmnd`, `struct task_struct`, `struct workqueue_struct`) and compiler features (`__attribute__((packed))`, anonymous unions/structs, bitfields, zero-length arrays, enum byte-mode attributes). The header is self-contained enough for C compilation but semantically depends on matching the target kernel’s exact BTF/type layout.

Integration role: this file is the architecture-specific contract between libbpf tools and a LoongArch 6.14-era kernel. Tools can include it to name kernel enums consistently, read fields from live kernel objects, and decode subsystem-specific states without vendoring each subsystem’s native headers.

Risks and caveats:
- Strong kernel-version coupling: any mismatch between this generated header and the running kernel can break BPF field reads or enum interpretation.
- Duplicate/aliased enum values are common here (`PG_*`, transport IDs, repeated register names with `___2` suffixes), so consumers must not assume uniqueness of names or values.
- Packed hardware protocol structs and mixed endianness fields make alignment and byte-order handling critical.
- This is only a partial chunk of a huge generated file; consumers should treat it as ABI data, not as authoritative behavioral documentation.

Study notes:
- Read this file by subsystem clusters rather than top-to-bottom: perf/tracing, net/qdisc/XDP, block/SCSI/RAID, device model, compression internals.
- Prioritize enums and structs actually referenced by nearby BPF programs; most of the file is bulk kernel surface area.
- LoongArch-specific anchors in this chunk are the clearest signal that this header is target-architecture materialization, not generic libbpf infrastructure.

### Chunk 4: `chunk-2ca0bbf6dbf9-00004-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

This chunk is a layout/ABI header, not executable logic. It appears to be an autogenerated `vmlinux`-style type dump for LoongArch, and this slice is especially storage- and platform-heavy: MPI2/MPT3SAS firmware message formats, SAS/SCSI/ATA/AHCI runtime structs, ACPI table/resource definitions, DRM/KMS objects, block-layer queueing types, and security/audit/AppArmor state. Its purpose in a `libbpf-tools` tree is to give BPF programs exact kernel-visible struct layouts for CO-RE field access.

Important visible symbols are mostly wire-format and kernel object definitions. The MPI2 family is the densest area: `Mpi2ConfigRequest_t`, `Mpi2ConfigReply_t`, `Mpi2SCSIIORequest_t`, `Mpi2SCSIIOReply_t`, `Mpi2RaidActionRequest_t`, `Mpi2ReplyDescriptorsUnion_t`, `Mpi2RequestDescriptorUnion_t`, and the many `MPI2_CONFIG_PAGE_*` / `MPI2_EVENT_DATA_*` structs describe firmware and driver command ABI. The chunk also exposes key runtime objects such as `__sk_buff`, `acpi_device`, `drm_connector`, `drm_crtc`, `drm_device`, `ata_device`, `ata_port`, `ahci_host_priv`, `bio`, `blk_mq_hw_ctx`, `blkcg_gq`, `audit_context`, and multiple AppArmor types. Binary-layout markers matter here: many structs are `__attribute__((packed))`, several use zero-length trailing arrays (`[0]`), and numerous unions model overlayed firmware or kernel ABI views.

Dependencies are almost entirely intra-header and kernel-wide: these definitions rely on earlier scalar aliases (`U8`, `U16`, `U32___2`, `U64`), enums, forward declarations, and core kernel types like `list_head`, `kref`, `work_struct`, `mutex`, `spinlock_t`, `atomic_t`, `wait_queue_head_t`, and device model structs. The MPI2 section also depends on other message subtypes declared elsewhere in the same header, such as `MPI2_VERSION_UNION`, `MPI2_SCSI_IO_CDB_EEDP32`, and descriptor types referenced by unions. Nothing here is standalone; consumers must include the surrounding header context.

Integration-wise, this chunk bridges BPF tooling to multiple kernel subsystems. The MPI2/SAS/SCSI/ATA/blk-mq portions are the most likely tracing targets for storage observability tools. The ACPI and DRM sections provide table/object layouts needed for platform or graphics introspection. Security objects (`aa_*`, `audit_*`) support tracing policy, audit, or LSM activity. Because the file is a flat type universe, its role is breadth and layout fidelity, not encapsulation.

Main risks are layout fragility and misuse. These are internal kernel and driver-private structs, many of which are version-sensitive and not stable source APIs. Packed structs and flexible/zero-length array tails make offset assumptions dangerous. The MPI2 request/reply structs are especially ABI-sensitive; a wrong field width or endian assumption would corrupt interpretation. Study this file by domain rather than linearly: first the MPI2 message families, then storage runtime structs, then ACPI/DRM, then block layer and security. For actual tool work, focus only on the few structs and fields a probe reads, because the surrounding surface area is enormous and mostly incidental.

### Chunk 5: `chunk-2ca0bbf6dbf9-00005-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

This chunk is part of a large generated kernel type layout header for LoongArch, used so BPF/libbpf-side code can compile against concrete kernel struct layouts without including live kernel headers. It is mostly data-model material: struct/union definitions, bitfields, flexible arrays, and ABI-facing ioctl/context types rather than executable logic.

- **Purpose**
  - Captures kernel memory layouts for tracing/probing targets and BPF helper contexts.
  - Bridges userspace tooling and kernel internals by exposing stable-at-build-time type shapes such as `struct bpf_map`, `struct bpf_prog`, `struct sk_buff`, `struct sock`, `struct btrfs_fs_info`, and many ioctl payload structs.
  - Includes both kernel-internal runtime state and user ABI structs, so the same header can support CO-RE-style field access, pretty-printing, and tooling-side decoding.

- **Important symbols / configuration visible here**
  - **Driver/network RX/TX state**: `napi_struct` tail, `bnx2_*` ring/IRQ/firmware structs. These are device-driver-private layouts useful for tracing NIC behavior.
  - **Packet/socket data path**: `iphdr`, `udphdr`, `bootp_pkt`, `sk_buff`, `sock_common`, `sock`, `xdp_md`, `xdp_buff`, `bpf_sock*`, `sk_msg*`, `sk_reuseport*`, `bpf_nf_ctx`.
  - **Core BPF object model**: `bpf_map`, `bpf_map_ops`, `bpf_prog`, `bpf_prog_aux`, `bpf_link`, `bpf_link_ops`, `bpf_verifier_env`, `bpf_verifier_state`, `bpf_reg_state`, `bpf_insn`, `bpf_insn_aux_data`, `union bpf_attr`.
  - **BPF runtime features**: ring buffer (`bpf_ringbuf`, `bpf_ringbuf_map`), local storage (`bpf_local_storage*`), hash/array/LRU map internals (`bpf_htab`, `bpf_array`, `bpf_lru*`), async/timer/work support (`bpf_async_cb`, `bpf_hrtimer`, `bpf_work`), trampolines (`bpf_trampoline`, `bpf_tracing_link`, `bpf_tramp_image`), struct ops (`bpf_struct_ops*`, `tcp_congestion_ops`), iterators (`bpf_iter_*`), BTF metadata (`btf`, `btf_type`, `btf_record`, `btf_show`).
  - **Filesystem/storage**: a large Btrfs cluster including on-disk structs (`btrfs_super_block`, `btrfs_root_item`, `btrfs_inode_item`, `btrfs_file_extent_item`) and in-memory runtime structs (`btrfs_fs_info`, `btrfs_root`, `btrfs_inode`, `btrfs_block_group`, `btrfs_transaction`), plus many `btrfs_ioctl_*` ABIs.
  - **Control-group / scheduler / misc kernel subsystems**: `cgroup*`, `cgroup_bpf`, `cfs_rq`, `sched_avg`, `clk*`, `clocksource*`, `cfg80211_*`, `cdrom_*`, `clone_args`, and other subsystem-visible data shapes.

- **Dependencies and integration role**
  - Depends heavily on prior typedefs/enums/macros not visible in this chunk: kernel scalar aliases (`u32`, `__be16`, `dma_addr_t`), enum tags (`enum bpf_prog_type`, `enum bpf_attach_type`, `enum btrfs_*`), and forward declarations.
  - Integration is layout-centric: BPF tools read these definitions to compute offsets/sizes and model kernel contexts, especially for program attach, verifier interaction, packet parsing, map inspection, and filesystem tracing.
  - `union bpf_attr`, `bpf_*_info`, and `btrfs_ioctl_*` structs are especially ABI-relevant because they mirror syscall/ioctl payloads used across the user/kernel boundary.

- **Risks**
  - **Kernel-version lock-in**: field order, bitfields, padding, and flexible-array placement are exact-layout sensitive; using this header against a different kernel build can silently misread memory.
  - **Architecture specificity**: this file is LoongArch-specific; register layouts like `pt_regs`/`user_pt_regs` and packing assumptions are not portable.
  - **Partial-view hazard**: the chunk begins mid-`napi_struct` and omits many related enums/macros/functions, so it is unsafe to reason about behavior beyond layout and naming.
  - **Mixed internal/ABI types**: some structs are stable userspace ABIs, others are volatile kernel internals. Treating them uniformly is a common source of brittle tooling.

- **Study notes**
  - Treat the file as a schema, not logic. Read it by subsystem cluster rather than top-to-bottom.
  - For BPF research, the highest-value types in this chunk are `union bpf_attr`, `bpf_map*`, `bpf_prog*`, `bpf_verifier_*`, `bpf_ctx_convert`, `sk_buff`, `sock`, `xdp_*`, `btf*`, and `bpf_struct_ops*`.
  - For storage tracing, the Btrfs section is valuable because it exposes both persistent on-disk records and live runtime state, making it possible to map trace data back to filesystem metadata structures.
  - Flexible arrays like `char data[0]`, `items[0]`, `stripes[0]` indicate variable-sized tail allocations; any tooling reading these must obtain the true allocation size from surrounding metadata, not `sizeof`.

### Chunk 6: `chunk-2ca0bbf6dbf9-00006-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

This chunk is a mid-file slice of a kernel layout header: it is almost entirely `struct`/`union`/typedef declarations for Linux 6.14 on LoongArch, with heavy emphasis on ABI-relevant memory layout rather than behavior. The visible content spans many kernel subsystems: memory management (`compact_control`, `cpuset`, `dev_pagemap`), configfs/sysctl/console (`config_item`, `configfs_*`, `console`, `ctl_table*`), crypto (`crypto_tfm`, `crypto_aead`, `crypto_skcipher`, `crypto_queue`), cpufreq/cpuidle (`cpufreq_policy`, `cpufreq_driver`, `cpuidle_device`), block/device-mapper (`dm_*`, `deadline_data`, `elevator_*`), DMA/dmabuf (`dma_buf`, `dma_fence`, `dma_device`, `dma_map_ops`), DRM/KMS (`drm_*` families), networking/ethtool/devlink (`ethtool_*`, `devlink_*`, `dst_entry`), USB/I2C/EFI/EHCI/DWC2, and several driver-private Intel `e1000_*` layouts. The file’s purpose in this repository subset is to make exact kernel type layouts available to libbpf/BPF tooling at compile time, especially where field offsets, bitfields, packed structs, flexible arrays, and nested unions matter.

Important symbols here are the “shape carriers” that BPF or low-level tooling would depend on: lifecycle-heavy kernel objects (`device`, `dentry`, `cred`, `dma_buf`, `drm_file`, `cpufreq_policy`), callback tables (`dev_pm_ops`, `ethtool_ops`, `drm_*_funcs`, `dma_fence_ops`, `crypto_type`, `cpufreq_driver`), and packed UAPI-ish payload structs (`ethtool_*`, `drm_mode_*`, `elf*`, EFI protocol unions). Dependencies are pervasive on earlier typedefs and forward declarations such as `u8`, `__le32`, `list_head`, `atomic_t`, `wait_queue_head_t`, `kobject`, `work_struct`, and many enums not shown in this chunk; this slice is not standalone. Integration-wise, the header is a central dependency for architecture-specific BPF builds: tools can include it to name kernel types and field layouts without re-declaring them manually. Risks are mainly layout fragility and overreach: many structs are arch- and kernel-version-specific, use bitfields/anonymous unions/zero-length or flexible arrays, and include collision-resolved generated names like `console___2`, `controller___2`, `e1000_hw___2`, `e1000_hw___3`, which are easy to misuse if code assumes canonical upstream names. Study notes: treat this as a generated layout catalog, not authored subsystem logic; when reading consumers, focus on the small subset of fields they actually dereference, and be cautious around packed protocol structs, driver-private state, and duplicated suffixed type names because those are the most ABI-sensitive parts visible here.

### Chunk 7: `chunk-2ca0bbf6dbf9-00007-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

This chunk is a generated kernel type snapshot, not handwritten logic. Its purpose is to expose LoongArch Linux 6.14 struct/union/enum layouts to `bcc/libbpf-tools`, so BPF programs and companion user space can compile against kernel-visible types without pulling full kernel headers at build time.

Important symbols in this slice are mostly ABI/layout carriers grouped by subsystem:
- Networking and ethtool: `ethtool_*`, `flow_dissector_*`, `flow_rule`, `flow_action*`, `fib*`, `flowi*`, `icmp*`, `igmp*`, `inet*`, `ipv6_*`, `igb_*`.
- Filesystems and VFS: `export_operations`, `ext2_*`, `ext4_*`, `file*`, `fs_context*`, `fs_parameter*`, `fscrypt_*`, `fsverity_*`, `fanotify_*`, `fsnotify_*`, `fiemap*`.
- Input/display/device plumbing: `input_*`, `evdev*`, `fb_*`, `gpio_*`, `hid_*`, `hda_*`, `i2c_*`.
- RDMA and other kernel subsystems: `ib_*`, `futex*`, `fscache*`, `fwnode_*`, `genl_*`, `hrtimer*`.

Dependencies are entirely on other kernel types visible by name in the same generated universe: primitive fixed-width types, endian-tagged integers, flexible-array structs, forward declarations, and core kernel container types like `list_head`, `rb_root`, `work_struct`, `mutex`, `spinlock_t`, `net_device`, `inode`, `super_block`, `file`, and `sk_buff`. This header is therefore tightly coupled to exact kernel BTF/type layouts rather than stable source APIs.

Integration role: this file acts as the architecture/version-specific type contract for libbpf tooling. The presence of storage (`ext4_sb_info`, `ext4_inode_info`), network routing (`fib6_info`, `fib_info`), device driver (`igb_adapter`, `hid_device`, `hda_codec`), and VFS (`file_operations`, `file_system_type`) structs indicates it supports probes that need to read deep kernel state across many subsystems. Nothing here implements behavior; it enables safe field access from tracing code.

Risks:
- Layout drift is the main risk. These definitions are kernel-version and architecture specific; using them against a mismatched runtime kernel can break field reads.
- Many structs use bitfields, flexible arrays, anonymous unions, and embedded synchronization primitives, all of which are fragile for manual offset assumptions.
- This chunk is partial and ends mid-definition (`inet_connection_sock_af_ops`), so it is not safe to assume completeness from this excerpt alone.
- Generated headers can expose internal-only structs (`ext4_sb_info`, `ib_device_ops`, `igb_ring`) whose fields are especially unstable across releases.

Study notes:
- Treat this as BTF-derived schema. The highest-value review path is to identify which exact structs the corresponding BPF programs dereference, then study only those fields.
- Prefer CO-RE-style field relocation logic over hard-coded offsets; this header exists to supply names and layouts, not stability.
- The densest ABI-relevant areas in this chunk are the networking path (`flow_*`, `fib*`, `inet*`), filesystem internals (`ext2_*`, `ext4_*`, `fscrypt_*`), and driver state blocks (`igb_*`, `hid_*`, `hda_*`, `ib_*`).
- Because this is generated, anomalies like repeated patterns, zero-length arrays, and broad subsystem coverage are expected and should not be interpreted as design cohesion.

### Chunk 8: `chunk-2ca0bbf6dbf9-00008-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

- **Purpose:** This chunk is a generated kernel type-layout header slice. From the path/name and contents, its job is to mirror Linux 6.14 LoongArch kernel structs, unions, bitfields, and function-pointer signatures so BPF/libbpf tooling can compile against stable field names and architecture-specific layouts without including in-tree kernel headers.

- **What this slice contains:** It is almost entirely data-structure ABI surface, not executable logic. The visible range covers large subsystems: socket/inet diagnostics, `io_uring`, `iomap`/`iommu`, IRQ core, ISO9660, JBD2, `ixgbe`, MegaRAID, memory management, KVM, LoongArch-specific virtualization/JIT/VDSO, Loongson SoC/display/GPIO/PCI blocks, and DRM/TTM display memory objects.

- **Important symbols and clusters:**
  - Networking/socket internals: `inet_diag_*`, `inet_hashinfo`, `request_sock`, `inet_timewait_sock`, `ipv6_pinfo`, `ipv6_stub`, `ip_tunnel*`, `ip6_tnl*`, `ip_mc_list`, `ip_sf_list`.
  - `io_uring` core ABI: `io_uring_sqe`, `io_uring_cqe`, `io_ring_ctx`, `io_kiocb`, `io_wq`, `io_submit_state`, `io_uring_params`, `io_sqring_offsets`, `io_cqring_offsets`.
  - Block/filesystem internals: `iomap*`, `journal_s`, `journal_head`, `jbd2_journal_handle`, `iso_*`, `isofs_*`, `loop_device`.
  - Device/driver surfaces: `input_dev`, `led_classdev`, `irq_chip`, `irq_desc`, `iommu_domain`, `iommu_ops`, `mdio_*`, `mii_bus`.
  - NIC driver state: extensive `ixgbe_*` hierarchy including `ixgbe_hw`, `ixgbe_adapter`, descriptor formats, PHY/MAC ops tables, ACI command structs.
  - RAID/HBA state: `megasas_*` command frames, controller info, instance/runtime state, queue/register mappings.
  - Security/keying: `lsm_static_calls_table`, `key`, `key_type`, `kern_ipc_perm`, `ipc_namespace`.
  - MM internals: `mm_struct`, `mem_cgroup`, `lruvec`, `maple_*`, `memblock*`, `memory_block`.
  - LoongArch-specific pieces: `jit_ctx`, `jit_data`, `union loongarch_instruction`, `kvm_arch`, `kvm_vcpu_arch`, `loongarch_ipi`, `loongarch_eiointc`, `loongarch_pch_pic`, `loongarch_vdso_*`.
  - Loongson graphics/platform: `lsdc_*`, `loongson_gfxpll*`, `loongson_gpio_chip*`, `loongson_pci*`, `loongson_rtc_priv`.

- **Dependencies:** Nearly every struct depends on core kernel container and synchronization types such as `list_head`, `hlist_*`, `rb_node`, `xarray`, `spinlock_t`, `mutex`, `atomic_t`, `refcount_t`, `timer_list`, `work_struct`, `rcu` callbacks, plus subsystem-local forward declarations. This header is therefore a cross-subsystem schema dump rather than a standalone module.

- **Integration role in the repo:** For `bcc/libbpf-tools`, this header is the architecture-specific source of truth for kernel field offsets/types when building tracing tools on LoongArch. Any BPF program that reads kernel memory through typed struct access can depend on these declarations instead of fragile hand-written replicas.

- **ABI/binary-tooling relevance:** Very high. The file encodes exact field order, flexible-array placement, anonymous unions, padding holes, and bitfields such as in `io_ring_ctx`, `ipv6_pinfo`, `ixgbe_*`, `kvm_run`, and `union loongarch_instruction`. Those details directly affect CO-RE relocation behavior and any tooling that inspects kernel memory layouts.

- **Risks:**
  - Architecture/version lock-in: this is clearly for LoongArch and kernel `614`; using it against a different kernel/BTF can silently misalign accesses.
  - Bitfields and anonymous unions are common here; they are especially sensitive to compiler/arch layout rules.
  - Some names have generator collision suffixes like `vf_data_storage___2`, `hwmon_buff___2`, `map_info___2`, indicating autogenerated disambiguation that may be awkward for manual consumers.
  - Many structs are internal kernel runtime state, not stable UAPI; fields may churn across kernel revisions even when the names persist.
  - This chunk is partial, so relationships to earlier/later typedefs, enums, and macros are incomplete in isolation.

- **Study notes:**
  - Treat this file as generated metadata, not handwritten design documentation.
  - For tracing work, focus first on high-value structs actually read by tools: `io_uring_*`, `kvm_*`, `mm_struct`, `task`-adjacent memory/accounting structs, and driver state like `ixgbe_adapter`.
  - The LoongArch-specific JIT/virtualization pieces are likely the most architecture-distinct part of this slice: `union loongarch_instruction` describes instruction encodings, while `jit_ctx`/`jit_data` and `kvm_vcpu_arch` expose the arch-specific execution model.
  - Because this file is broad and flat, practical navigation is by subsystem prefix (`io_`, `ixgbe_`, `kvm_`, `loongarch_`, `lsdc_`, `megasas_`) rather than by file-local structure.

### Chunk 9: `chunk-2ca0bbf6dbf9-00009-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

Partial `vmlinux` type dump for LoongArch, exposing kernel layout/ABI metadata rather than executable logic. This chunk is dominated by struct, union, typedef, bitfield, flexible-array, and callback-table declarations; its main value is preserving exact in-kernel memory layouts for BPF/libbpf-side compilation and field access.

Purpose and visible scope:
- Large cross-subsystem type surface spanning MM (`mm_walk`, `mmu_gather`, `mmu_notifier*`), mount/ns (`mnt_namespace`, `mount`, `nsproxy`), modules (`module`, `module_kobject`, `module_attribute`), networking (`net`, `net_device`, `net_device_ops`, neighbour/route/bridge/netfilter/netlink/nexthop/MPTCP), storage (`nvme_*`, `nvmem_*`), filesystems/RPC (`nfs*`, `nfsd*`, `rpc_*`), device tree (`of_*`), and various driver-private structs.
- This is layout data, not policy code. The “important symbols” are the anchor structs and ops tables that other code can safely introspect when BTF/CO-RE matches.

Important symbols and configuration surfaces visible here:
- Core kernel object roots: `module`, `mount`, `net`, `net_device`, `nfs_client`, `nfs_server`, `nvme_ctrl`, `nvme_dev`, `nsproxy`.
- Callback/ops tables that define subsystem integration points: `mmu_notifier_ops`, `mptcp_sched_ops`, `net_device_ops`, `ndisc_ops`, `neigh_ops`, `msi_domain_ops`, `netfs_request_ops`, `nfs_rpc_ops`, `nvme_ctrl_ops`, `nfsd4_layout_ops`, `nfsd4_operation`.
- ABI-sensitive packed/protocol structs: `nvme_command` and command variants, `nvme_completion`, `nvmf_*`, `msdos_partition`, `mpt3_ioctl_*`, `nlmsghdr`, `nlattr`, `ndmsg`, `nf_conntrack_tuple`, many NFS/NFSD XDR-facing request/response structs.
- Exact layout hazards are visible throughout: flexible arrays (`... [0]`, `[1]`), anonymous unions, duplicated “status/reset” overlay unions, many bitfields, `__attribute__((packed))`, and explicit endian-tagged fields (`__le*`, `__be*`).

Dependencies and integration role:
- Heavy dependence on kernel primitive/container types that are only forward-declared here (`struct sock`, `struct inode`, `struct sk_buff`, `struct device`, `struct rpc_task`, etc.). This header assumes the consumer only needs layout/type names, not implementations.
- Integration-wise, these declarations let BPF/libbpf tooling compile probes against stable field names while deferring final offset resolution to BTF/CO-RE. The chunk is especially relevant for tracing networking, NFS/NVMe, namespace, and module internals.

Risks:
- Extremely version- and config-sensitive. Field order, bitfields, array sizes, and optional members can drift across kernel releases or config variants; any direct non-CO-RE offset assumptions would be fragile.
- Protocol-facing structs (`nvme_*`, `nl*`, `nfs*`, `mpt3_ioctl_*`) are endian- and packing-sensitive; misuse can silently corrupt decoding.
- Flexible-array and zero-length-array members mean “size of struct” is often not the full object shape.
- The header exposes many private driver/internal structs (`mvs_*`, `mvumi_*`, `mraid_*`), which are poor long-term probe targets unless strictly necessary.

Study notes:
- Treat this chunk as a schema catalog. Start from top-level anchors (`net`, `net_device`, `module`, `nfs_client`, `nvme_ctrl`) and then follow their embedded ops tables and linked-list members.
- For eBPF research, the most probe-relevant clusters in this slice are:
  `net`/`net_device`/`net_device_ops`,
  `neigh*`/`nf_*`/`netlink_*`,
  `mptcp_*`,
  `nfs_*`/`nfsd_*`,
  `nvme_*`.
- When reading, separate “state carrier” structs from “operations table” structs; that is the main architectural pattern in this chunk.

### Chunk 10: `chunk-2ca0bbf6dbf9-00010-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

This chunk is a mid-file slice of an auto-generated `vmlinux.h`-style kernel type header for LoongArch, intended to expose kernel BTF-derived C layouts to `libbpf-tools`. Its purpose is ABI description, not behavior: it defines struct/union/type layouts that BPF programs and user-space loaders can reference for CO-RE relocation and field access.

Important visible symbol groups:
- USB/storage/filesystem/networking: `ohci_hcd`, `ovl_*`, `p9_*`, `packet_*`, `page_pool*`, `phy_*`, `phylink*`, `rds_*`, `rpc_*`, `rio_*`, `sas_*`.
- Device/bus/core kernel objects: `pci_*`, `platform_*`, `pwm_*`, `power_supply*`, `proc_*`, `regmap*`, `reset_control*`, `request*`, `request_queue`.
- Tracing/perf/scheduler/mm: `perf_*`, `pmu`, `ring_buffer_*`, `rcu_*`, `rq`, `sched_*`, `zone`, `pglist_data`, `scan_control`.
- Userspace ABI-facing structs: `perf_event_attr`, `sigcontext`, `ucontext`, `ptp_*`, `rtc_*`, `rusage`, `pollfd`, `sadb_*`, `rtmsg`.

Dependencies and shape:
- Nearly every definition depends on core kernel types declared elsewhere in the same generated header: `spinlock_t`, `list_head`, `rb_node`, `atomic_t`, `device`, `net_device`, `file`, `inode`, `work_struct`, `timer_list`, `mutex`, `wait_queue_head_t`, `refcount_t`, and subsystem enums.
- The chunk contains many function-pointer vtables and driver ops tables (`pci_driver`, `platform_driver`, `phy_driver`, `pwm_ops`, `rpc_xprt_ops`, `sched_class`), which matter because BTF consumers may inspect embedded ops pointers or enclosing objects.
- A large number of flexible-array and packed ABI structs appear here (`ovl_fb`, `p9_rdir`, `perf_branch_stack`, `proc_dir_entry.inline_name`, `ptp_header`, `rds_*` packed records), so exact field order/alignment is significant.

Integration role in the repo:
- In `bcc/libbpf-tools`, this header is typically included by BPF probes/tools instead of depending on in-tree kernel headers.
- The file gives a frozen kernel-layout snapshot for a specific kernel/arch combination; tools built against it rely on CO-RE/BTF compatibility rather than source-level kernel header inclusion.
- This specific slice covers many runtime-observable subsystems often traced by BPF: block I/O, networking, perf, scheduler, RCU, procfs, PHY/phylink, and RPC/RDS.

Risks:
- Strong kernel-version coupling: struct layouts like `task_struct`-adjacent scheduler types, `request_queue`, `perf_event`, `pci_dev`, `phy_device`, and `rpc_xprt` are highly version-sensitive.
- Arch specificity: this is under `loongarch/`; field layout assumptions may not match x86/arm headers even when names do.
- Generated-header maintenance risk: manual edits would be fragile and likely lost on regeneration.
- This chunk is partial, so any missing surrounding typedefs/macros/enums must not be guessed when consuming it.

Study notes:
- Treat this as a type database. The most useful reading strategy is by subsystem cluster, not linearly.
- For BPF work, prioritize structs that are stable access roots: `request`, `request_queue`, `perf_event`, `pci_dev`, `phy_device`, `rpc_clnt`, `rq`, `rcu_data`, `zone`.
- Watch for embedded locks, refcounts, lists, and flexible arrays; those usually mark lifetime/concurrency boundaries and are the highest-risk fields for tracing code.
- Because there are no functions here, semantic meaning must come from field names and subsystem conventions only; behavior should be confirmed in the actual kernel implementation before relying on any field.

### Chunk 11: `chunk-2ca0bbf6dbf9-00011-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

**Purpose**  
This chunk is part of an auto-generated kernel type snapshot header for LoongArch, likely emitted from kernel BTF for `libbpf`/BCC tooling. It does not implement behavior; it preserves C type layouts, field names, bitfields, flexible arrays, callback signatures, and packing so eBPF-side code can compile against kernel structure definitions and reason about offsets.

**Important symbols and configuration visible here**  
The visible slice is a broad cross-section of kernel ABI surface rather than one subsystem:
- Filesystem/Btrfs: `scrub_ctx`, `send_ctx`, `share_check`.
- SCSI/storage: `scsi_cmnd`, `scsi_device`, `scsi_disk`, `scsi_host_template`, `sg_*` types.
- Networking/SCTP: `sctp_association`, `sctp_transport`, `sctp_chunk`, `sctp_sock`, `sctp_stream*`.
- Security/seccomp/LSM/SELinux: `seccomp_filter`, `seccomp_notif*`, `security_hook_list`, `security_list_options`, `selinux_state`, `sidtab`.
- Core kernel/process state: `signal_struct`, `super_block`, `super_operations`, `task_struct`, `thread_struct`.
- Crypto/hash/cipher interfaces: `shash_alg`, `sig_alg`, `skcipher_alg`.
- Device/driver frameworks: `spi_controller`, `spi_device`, `spi_mem_op`, `tb_*` Thunderbolt types, `stmmac_*` Ethernet driver structs.
- Audio UAPI/kernel structs: large `snd_*` family including PCM/compress/control/timer interfaces.
- Traffic control/offload: `tc_action`, `tc_action_ops`, `tc_*_offload`, `tcf_block`.

Notable ABI-sensitive patterns:
- Extensive bitfields: e.g. `scsi_device`, `sctp_chunk`, `sfp_eeprom_base`, `task_struct`.
- Flexible array members: e.g. `data[0]`, `stream_status[0]`, `inserted_transfers[0]`.
- Packed wire/UAPI structs: e.g. `sctp_paddrparams`, `sctp_signed_cookie`, Thunderbolt DROM/XDomain headers.
- Many function-pointer vtables defining subsystem contracts: `super_operations`, `spi_controller_mem_ops`, `stmmac_ops`, `tb_cm_ops`, `tc_action_ops`.

**Dependencies and integration role**  
This header depends on many kernel base types already declared elsewhere in the same generated file: `struct list_head`, `atomic_t`, `spinlock_t`, `ktime_t`, `work_struct`, `timer_list`, `device`, `sock`, `inode`, `page`, `sk_buff`, and many enums. Integration-wise, these declarations let BPF/libbpf tools compile field accesses against concrete kernel layouts for this exact arch/version pair; the header is an ABI description layer between tracing programs and the running kernel.

**Risks**  
- High layout fragility: this file is only valid for the kernel/arch/BTF version it was generated from. `task_struct`, `thread_struct`, `super_block`, `scsi_device`, `stmmac_priv`, etc. are especially offset-sensitive.
- Bitfields and packed structs are easy to misuse from BPF/C if code assumes portable layout rules.
- Flexible-array members and unions mean visible size is contextual; consumers must not infer full allocation sizes from the declaration alone.
- This chunk is declaration-only. Any behavioral conclusions about scheduling, SCTP, seccomp, SPI, or Thunderbolt logic would require corresponding `.c` files, which are not visible here.
- LoongArch-specific content is present in `thread_struct` and related task state, so cross-arch assumptions would be unsafe.

**Study notes**  
Read this file as a type map, not as executable logic. For research, focus on:
- Stable anchor structs BPF programs commonly traverse: `task_struct`, `super_block`, `sock`-adjacent SCTP structs, `scsi_cmnd`, `spi_controller`, `stmmac_priv`.
- Vtable structs to understand subsystem extension points: `super_operations`, `scsi_host_template`, `spi_controller_mem_ops`, `stmmac_ops`, `tb_cm_ops`, `tc_action_ops`.
- UAPI-facing layouts (`sg_io_hdr`, `sg_io_v4`, many `snd_*`, `seccomp_notif*`, `statx`) because they matter for binary compatibility and tracing decoded ioctl/syscall payloads.
- Any tool using this header should treat it as generated kernel ABI material and regenerate it when the target kernel changes.

### Chunk 12: `chunk-2ca0bbf6dbf9-00012-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

This chunk is a generated kernel type-layout header segment, not handwritten logic. Its purpose is to expose exact LoongArch Linux 6.14-era struct/enum ABI needed by BPF/libbpf tooling to compile and read kernel memory safely. The visible region is heavily networking- and tracing-oriented, plus some thermal/timekeeping internals.

Important symbols and layout groups:
- Traffic control / qdisc / classifier ABI: `tcf_block_ext_info`, `tcf_chain`, `tcf_proto`, `tcf_proto_ops`, `tcf_exts`, `tcf_mirred`, `tcf_pedit`, `tcf_qevent`, `tcmsg`, `tcx_entry`, `tcx_link`. These define classifier chains, action arrays, template hooks, offload callbacks, and qdisc/BPF attachment points.
- TCP/TLS socket state: `tcp_sock`, `tcp6_sock`, `tcp_info`, `tcp_md5sig_key`, `tcp_ao_key`, `tcp_fastopen_*`, `tcp_request_sock_ops`, `tcp_skb_cb`, `tcphdr`, `tls_context`, `tls_prot_info`, `tls_crypto_info*`, `tls_sw_context_rx`, `tls_sw_context_tx`, `tlsdev_ops`. These are ABI-critical for BPF programs or tools that inspect connection state, congestion control, auth options, TLS offload, or skb metadata.
- Thermal, timing, scheduler-adjacent internals: `thermal_cooling_device*`, `thermal_zone_device*`, `thread_info`, `throtl_*`, `tick_sched`, `timekeeper`, `timer_base`, `timerfd_ctx`, `tmigr_*`. These support observability of kernel subsystems but also show how broad this header’s kernel surface is.
- Packet mmap / tracing ABI: `tpacket*`, `trace_array`, `trace_buffer`, `trace_event_call`, `trace_event_class`, `trace_event_file`, `trace_event_fields`, then a very large run of `trace_event_data_offsets_*` and `trace_event_raw_*` structs for ftrace/perf event payloads.

Dependencies and integration role:
- The header depends on many kernel core types already declared elsewhere in the same generated file: `struct sk_buff`, `struct sock`, `struct net_device`, `struct list_head`, `struct callback_head`, `spinlock_t`, `refcount_t`, `ktime_t`, `struct module`, etc.
- Integration is structural rather than behavioral: BPF programs and low-level tooling include these definitions so field offsets, flexible-array tails, bitfields, and nested structs match the running kernel’s BTF/layout expectations.
- The `trace_event_data_offsets_*` / `trace_event_raw_*` pairs are especially relevant for decoding tracepoint payloads. The `__data_loc_*` fields signal variable-length string/blob storage conventions used by tracepoints.

Risks:
- This file is highly ABI-sensitive. Any manual edits can silently break CO-RE assumptions, tracepoint decoding, or direct field reads from kernel memory.
- Many structs use bitfields, zero-length/flexible arrays, anonymous unions/structs, and arch-dependent padding (`long: 64`, cacheline markers). These are easy to misread and unsafe to re-declare independently.
- The chunk is only a partial view; several types are incomplete here, so conclusions should stay at layout/interface level rather than subsystem behavior.

Study notes:
- Treat `tcf_*`, `tcp_*`, `tls_*`, `tpacket*`, and `trace_event_*` as the highest-value clusters in this chunk for libbpf tools work.
- For tracepoints, map three layers together: event registry (`trace_event_call`/`trace_event_class`), dynamic-field metadata (`trace_event_data_offsets_*`), and actual payload layout (`trace_event_raw_*`).
- For socket research, `tcp_sock` + `tcp_info` + `tcp_skb_cb` + `tls_context` capture most of the observable transport/TLS state exposed here.
- The naming and content strongly suggest this header is generated from kernel type metadata; it should be studied as a machine-produced ABI mirror, not as a source of control flow.

### Chunk 13: `chunk-2ca0bbf6dbf9-00013-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

Purpose: this chunk is a generated kernel type-layout header slice, not hand-written logic. It exposes concrete struct layouts for a LoongArch Linux 6.14 kernel surface, covering tracepoint payloads plus core subsystem internals. The visible content is dominated by data definitions that BPF/libbpf-side code can use for typed field access.

Important symbols/configuration:
- Tracepoint payload structs: many `trace_event_raw_*` records such as `trace_event_raw_sys_enter`, `trace_event_raw_sys_exit`, `trace_event_raw_tcp_probe`, `trace_event_raw_xdp_*`, `trace_event_raw_xfs_*`, `trace_event_raw_xhci_*`, `trace_event_raw_xprt_*`. These model per-event binary payloads emitted by kernel tracing.
- Tracing infrastructure: `tracepoint`, `tracer`, `tracer_flags`, `trace_probe_event`, `trace_uprobe`, `trace_probe_log`, `trace_parser`, `trace_pid_list`, `trace_event_call`-adjacent state via embedded members.
- Major subsystem ABI/type surfaces:
  - TTY/UART: `tty_driver`, `tty_struct`, `tty_operations`, `tty_ldisc_ops`, `uart_8250_port`, `uart_ops`, `uart_driver`.
  - UDP/XDP/VXLAN: `udp_sock`, `udp_table`, `udp_tunnel_*`, `xdp_frame`, `xdp_sock`, `xdp_umem`, `vxlan_dev`, `vxlan_sock`, `vxlan_fdb`.
  - USB/XHCI: `urb`, `usb_device`, `usb_interface`, `usb_gadget`, `usb_hcd`, `usb_request`, many USB descriptor structs, plus `trace_event_raw_xhci_*`.
  - Virtio: `virtio_device`, `virtio_driver`, `virtqueue`, `vring*`, `virtio_blk*`, `virtio_pci_device`.
  - XFRM/IPsec: `xfrm_state`, `xfrm_policy`, `xfrm_type`, `xfrm_usersa_info`, related userspace ABI structs.
  - XFS: extensive on-disk, in-memory, and trace structs such as `xfs_sb`, `xfs_dinode`, `xfs_inode`, `xfs_btree_cur`, `xfs_buf`, `xfs_log_item`, `xfs_attr*`, `xfs_da*`, `xfs_bulkstat`, `xfs_trans_resv`.
- Layout-sensitive patterns: flexible arrays (`[0]`), packed structs (`__attribute__((packed))`), bitfields, endianness-tagged integers (`__be*`, `__le*`), and opaque forward declarations.

Dependencies:
- Relies on prior typedefs/enums/forward declarations elsewhere in the same header, e.g. `xfs_agnumber_t`, `dma_addr_t`, `enum usb_device_speed`, `enum xfs_group_type`, `struct trace_entry`.
- Encodes Linux internal subsystem types rather than standalone library interfaces.
- Consumers must compile with matching kernel-style integer and attribute definitions.

Integration role:
- This file serves as an ABI/type bridge between BPF/libbpf tooling and kernel memory/tracepoint layouts.
- The trace-event structs are especially relevant for BPF programs attaching to tracepoints/raw tracepoints.
- The broader subsystem structs enable selective field reads from kernel objects when probes inspect sockets, USB state, XFS metadata, workqueues, virtio rings, and similar internals.

Risks:
- Extremely version- and architecture-sensitive: offsets, padding, enum widths, and bitfields can drift across kernel releases/configs.
- The chunk mixes stable-ish UAPI-looking structs with highly unstable internal structs; treating them equally is dangerous.
- Flexible arrays and packed/on-disk structs are easy to misuse if code assumes fixed trailing storage or native alignment.
- Pointer-heavy structs here expose shape, not ownership/lifetime guarantees; dereference safety depends on probe context.
- XFS and tracing structs are particularly dense; many fields are only meaningful with subsystem-specific invariants not present in this chunk.

Study notes:
- Treat this as generated schema. Read by subsystem cluster, not top-to-bottom.
- For tracing work, start with `trace_event_raw_*` plus `tracepoint`/`tracer`.
- For networking probes, focus on `udp_*`, `xdp_*`, `vxlan_*`, `xfrm_*`.
- For storage/filesystem probes, the XFS block at the end is the highest-signal region in this chunk.
- Any code using these layouts should prefer minimal field access and revalidate against the exact target kernel/BTF.

### Chunk 14: `chunk-2ca0bbf6dbf9-00014-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

- Purpose: this chunk is a generated kernel-layout header fragment for LoongArch. It captures BTF-relevant type layouts and function-pointer signatures rather than executable logic. The visible slice is dominated by XFS internals, xHCI USB controller structs, AF_XDP/XDP and `xtables` networking structs, compression/memory-pool structs, and a very large set of BPF/helper/tracepoint typedefs.

- Important symbols and configuration:
  - XFS state and log plumbing: `struct xfs_mount`, `xfs_perag`, `xfs_quotainfo`, `xfs_trans`, `xlog`, `xlog_in_core`, `xlog_ticket`, `xfs_refcount_intent`, `xfs_rmap_intent`, `xfs_rtgroup`.
  - xHCI device/controller ABI layouts: `struct xhci_hcd`, `xhci_ring`, `xhci_segment`, `xhci_interrupter`, `xhci_port`, `xhci_container_ctx`, `union xhci_trb`.
  - AF_XDP/XDP data path types: `xsk_buff_pool`, `xsk_queue`, `xsk_map`, `xsk_dma_map`, `xsk_tx_metadata`.
  - Netfilter extension ABI: `xt_match`, `xt_target`, `xt_table`, `xt_table_info`, `xt_action_param`, `xt_tcp`, `xt_udp`.
  - Compression / memory / storage support types: `xz_dec*`, `zpool*`, `zs_pool`, `zspage`, `zswap_pool`, `zstd_ctx`.
  - BPF/BTF signatures: `bpf_func_t`, `bpf_prog_run_fn`, many `btf_bpf_*` helper typedefs, and many `btf_trace_*` tracepoint callback typedefs.

- Dependencies visible in the chunk:
  - Heavy reliance on kernel core types and forward declarations such as `struct workqueue_struct`, `struct xarray`, `struct list_head`, `struct dentry`, `struct usb_hcd`, `struct sk_buff`, `struct bpf_map`, `struct sock`, `struct inode`, `struct seq_file`.
  - Uses kernel integer/endian types like `__le32`, `__be64`, `u64`, `atomic_t`, `spinlock_t`, `uuid_t`.
  - Flexible/zero-length array patterns appear repeatedly, e.g. `...[0]`, which matter for layout-sensitive tooling.

- Integration role:
  - This header exists to let libbpf/BCC tooling compile architecture- and kernel-specific probes against exact kernel layouts and callable signatures.
  - The XFS and xHCI structs are especially relevant for deep tracing of filesystem and USB internals; the `btf_bpf_*` and `btf_trace_*` typedefs map helper and tracepoint calling conventions into C.

- Risks:
  - Extremely version-sensitive: these are internal kernel layouts, not stable UAPI.
  - Bitfields, packed structs, flexible arrays, and embedded locks/counters make offset assumptions fragile.
  - Helper/trace typedef presence does not guarantee the target kernel actually exposes or permits them at runtime.
  - Because this is only a chunk, relationships to macros, enums, and companion definitions elsewhere in the file are incomplete.

- Study notes:
  - Treat this file as ABI metadata, not behavior documentation.
  - The chunk is organized by subsystem families; that is the fastest way to navigate it.
  - For BPF research, prioritize stable helper signatures and only read deep struct fields when the probe truly needs kernel-private state.
  - The XFS naming patterns are useful landmarks: intent/done pairs (`rui`/`rud`, `xmi`/`xmd`), mount/per-AG/log layers, and trace typedef families prefixed with `btf_trace_xfs_...`.

### Chunk 15: `chunk-2ca0bbf6dbf9-00015-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

Purpose: this chunk is the tail of an auto-generated `vmlinux` BTF header for the `loongarch` target, apparently keyed to a 6.14 kernel. It exposes kernel type/function signatures to eBPF/libbpf programs so they can compile CO-RE-style code against kernel tracepoints, kfuncs, and internal structs without shipping full kernel headers.

Important symbols/configuration: the first large block is almost entirely `typedef`s for callback/function-pointer signatures. The `btf_trace_*` names mirror kernel tracepoint callback ABIs, especially for XFS (`btf_trace_xfs_*`), xHCI (`btf_trace_xhci_*`), XFS log (`btf_trace_xlog_*`), and RPC transport (`btf_trace_xprt_*`). The next block defines many generic kernel callback aliases such as `cleanup_cb_t`, `device_iter_t`, `parse_pred_fn`, `writepage_t`, `xfs_btree_query_range_fn`, and `xprt_switch_find_xprt_t`; these are type-shape definitions rather than implementations. Near the end, there are forward declarations for a few structs and then the main eBPF-facing section under `#ifndef BPF_NO_KFUNC_PROTOTYPES`, which declares many `extern ... __weak __ksym` kfunc prototypes such as `bpf_arena_alloc_pages`, `bpf_cpumask_*`, `bpf_dynptr_*`, `bpf_iter_*`, `bpf_rbtree_*`, `bpf_task_*`, `bpf_wq_*`, and networking/TCP helpers like `cubictcp_*` and `tcp_*`. `#ifndef BPF_NO_PRESERVE_ACCESS_INDEX` / `#pragma clang attribute pop` indicates this file participates in preserve-access-index/CO-RE compilation mode.

Dependencies: every signature depends on kernel structs and typedefs defined earlier in this header or provided by the BPF toolchain (`struct xfs_inode`, `struct xhci_ring`, `struct rpc_xprt`, `struct bpf_dynptr`, `u32`, `__be32`, etc.). The kfunc declarations also depend on compiler attributes/macros such as `__weak`, `__ksym`, and `__bpf_fastcall`, so the consuming build must use a BPF-aware Clang/libbpf environment.

Integration role: this header is ABI glue. BPF programs in `libbpf-tools/loongarch` can include it to get exact kernel-visible types and callable kfunc prototypes for this architecture/kernel pairing. The trace callback typedefs let programs declare typed handlers or attach points safely; the kfunc declarations let programs call verifier-approved kernel functions directly when available.

Risks: this file is tightly coupled to one kernel/BTF snapshot, so using it against a mismatched kernel can break field offsets, symbol availability, or verifier expectations. The `__weak __ksym` declarations compile even when runtime support is absent; actual loadability still depends on kernel config, BTF export, and verifier policy. Because this is generated surface area, manual edits are brittle and likely to be overwritten. The header is also huge, so churn can obscure meaningful ABI changes in review.

Study notes: treat this as generated ABI metadata, not business logic. Focus first on the guard macros and the kfunc families actually used by nearby BPF programs. When reading the trace typedefs, group them by subsystem rather than line-by-line. For debugging loader/verifier issues, the most important facts here are kernel-version specificity, the exact kfunc signature shapes, and whether a symbol is only forward-declared versus fully defined earlier in the header.
