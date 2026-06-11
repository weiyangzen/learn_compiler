# Research: sources/bcc/libbpf-tools/loongarch/vmlinux.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bcc/libbpf-tools/loongarch/vmlinux.h`
Chunk count: 15

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux.h/chunk-2ae3c37099ff-00001-of-00015_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux.h/chunk-2ae3c37099ff-00002-of-00015_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux.h/chunk-2ae3c37099ff-00003-of-00015_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux.h/chunk-2ae3c37099ff-00004-of-00015_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux.h/chunk-2ae3c37099ff-00005-of-00015_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux.h/chunk-2ae3c37099ff-00006-of-00015_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux.h/chunk-2ae3c37099ff-00007-of-00015_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux.h/chunk-2ae3c37099ff-00008-of-00015_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux.h/chunk-2ae3c37099ff-00009-of-00015_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux.h/chunk-2ae3c37099ff-00010-of-00015_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux.h/chunk-2ae3c37099ff-00011-of-00015_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux.h/chunk-2ae3c37099ff-00012-of-00015_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux.h/chunk-2ae3c37099ff-00013-of-00015_research.md` |
| 14 | 3407872-3670016 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux.h/chunk-2ae3c37099ff-00014-of-00015_research.md` |
| 15 | 3670016-3706101 | `Docs/researches/chunks/sources/bcc/libbpf-tools/loongarch/vmlinux.h/chunk-2ae3c37099ff-00015-of-00015_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-2ae3c37099ff-00001-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

Purpose: this is a generated kernel type/constant mirror for LoongArch BPF tooling. In the visible chunk it serves mainly as an ABI header: it exposes kernel enum values and typedef-enums so libbpf-based programs can compile against kernel BTF/CO-RE metadata without pulling in normal kernel headers.

Important symbols/configuration:
- `__VMLINUX_H__` header guard.
- `#pragma clang attribute push (__attribute__((preserve_access_index)), apply_to = record)` gated by `BPF_NO_PRESERVE_ACCESS_INDEX`; this is the key CO-RE setting that preserves field-access metadata for BPF relocations.
- Helper attribute macros:
  - `__ksym` for `.ksyms`
  - `__weak`
  - `__bpf_fastcall` when the compiler supports it
- The chunk is dominated by thousands of enum constants spanning kernel subsystems: BPF/BTF, ACPI, AHCI/ATA/NVMe, netlink/rtnetlink, XDP/XFRM, filesystems (`btrfs`, `ext4`, `xfs`), audio/HDA, ethtool, NFS/RPC, IRQ/MM, io_uring, TLS, SFP, e1000, ZSTD, EFI, etc.
- Visible typed enums such as `BIT_DStream_status`, `EFI_PCI_IO_PROTOCOL_WIDTH`, `ZSTD_ErrorCode`, `ZSTD_cParameter`, `acpi_execute_type`, and many others indicate that this header carries not just raw constants but named enum types expected by generated BTF-derived C.

Dependencies:
- Clang-specific attributes and libbpf CO-RE expectations.
- Kernel BTF-derived layout/content; the file is effectively downstream of a specific kernel’s `vmlinux` type info.
- BPF-side code that includes this header for symbol/type resolution.

Integration role:
- This header is the contract layer between `bcc/libbpf-tools` BPF sources and the target LoongArch kernel ABI.
- Numeric enum stability matters here more than human readability: BPF programs, helpers, netlink message parsing, and subsystem-specific tracing logic may depend on exact values.
- The visible content suggests this file is reused broadly across many tools rather than tailored to one subsystem.

Risks:
- Strong kernel-version coupling: regenerated headers can silently change enum presence/values, affecting probe behavior or compile compatibility.
- Very large generated surface area increases noise and review difficulty; most constants are unrelated to any one tool.
- Aliased/repeated values are common here and intentional, but they can confuse manual consumers.
- The chunk is partial and ends mid-enum, so the visible view is not self-contained; matching `#pragma ... pop`, structs, and other types may appear later and are not visible here.

Study notes:
- Treat this as generated ABI data, not hand-maintained logic.
- For understanding a specific tool, search for the exact enum/type names it uses rather than reading this file linearly.
- The most operationally important visible piece is the CO-RE setup at the top; the rest is reference data for compilation and relocation.

### Chunk 2: `chunk-2ae3c37099ff-00002-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

This chunk is a middle slice of an auto-generated `vmlinux.h` for LoongArch, not handwritten logic. Its purpose is to expose kernel BTF-derived types and constants to BPF/libbpf tool sources at compile time, especially enum values that must match the target kernel ABI exactly. The visible content is almost entirely `enum` definitions plus a few `typedef` aliases, so this section functions as a constant/ABI catalog rather than executable code.

Important symbols in this slice cluster into a few high-value groups. The biggest is BPF ABI surface: `enum bpf_cmd`, `bpf_attach_type`, `bpf_func_id`, `bpf_map_type`, `bpf_prog_type`, `bpf_link_type`, `bpf_reg_type`, `bpf_return_type`, `bpf_core_relo_kind`, and related verifier/type-flag enums define userspace-visible command IDs, helper IDs, attach points, verifier register classes, and CO-RE relocation kinds. There is also strong LoongArch relevance via `loongarch_gpr`, `loongarch_regset`, `cpu_type_enum`, `invtlb_ops`, `fixed_addresses`, `loongson_*`, and `lsdc_*`, which expose architecture- and platform-specific register IDs and hardware constants. The rest of the chunk covers many kernel subsystems with ABI-sensitive enums: networking (`net_device_flags`, `netdev_cmd`, `ethtool_*`, `nl80211_*`, `nf_*`, `ip_conntrack_*`), storage/filesystems (`nvme_*`, `btrfs_*`, `ext4_*`, `nfs*`, `ovl_*`), graphics/display (`drm_*`, `hdmi_*`, `edid_block_status`), RDMA/IB (`ib_*`), and async I/O (`io_uring_*`). Small typedefs like `zstd_error_code`, `gro_result_t`, `irqreturn_t`, and `netdev_tx_t` alias enums/types into the names expected by kernel-facing code.

Dependencies are implicit and type-level. This header depends on prior definitions elsewhere in the same generated file for types such as `ZSTD_ErrorCode`, and it carries forward declarations like `enum landlock_rule_type;` and `enum nf_nat_manip_type;` that are unresolved within this chunk alone. Many enums use `__attribute__((mode(byte)))`, indicating exact storage-size requirements carried over from kernel definitions. Integration-wise, this file is the architecture-specific kernel model that libbpf-based tools include so BPF programs can compile against kernel layouts and constant values without including in-tree kernel headers directly.

Main risks are ABI drift and generated-header quirks. If this `vmlinux.h` is out of sync with the running LoongArch kernel, enum values or available symbols may differ, which can break probes or produce subtle verifier/runtime mismatches. The generated suffixes like `___2`/`___3` show name-collision disambiguation from BTF extraction; these are mechanically correct but easy to misuse if someone expects canonical kernel spellings. Because this is only a partial chunk, any study of a specific symbol should verify its surrounding typedefs/structs elsewhere in the full header. Study notes: treat this file as a snapshot of kernel ABI, not a place for manual edits; for BPF tooling, prioritize the BPF-, netdev-, tracing-, and LoongArch-specific enums first, since those are the most likely to affect probe attachment, helper availability, register decoding, and CO-RE behavior.

### Chunk 3: `chunk-2ae3c37099ff-00003-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

This chunk is a partial kernel ABI/type snapshot for LoongArch-oriented `libbpf` tooling. It contains no behavior; its value is in mirroring kernel enums, typedefs, unions, bitfields, and struct layouts so BPF/user-space tracing code can compile against concrete kernel data shapes.

Important symbols and configuration visible here:
- Architecture-specific pieces include `perf_event_loongarch_regs`, `vvar_pages`, `__PAGE_SIZE = 16384`, and many LoongArch instruction/opcode enums such as `reg0i15_op`, `reg1i20_op`, `reg2i12_op`, `reg3_op`.
- Cross-subsystem constant sets are extensive: `perf_*`, `pci_*`, `pcie_*`, `scsi_*`, `xdp_*`, `skb_drop_reason`, `sock_flags`, `tcp_*`, `usb_*`, `xfrm_*`, `xfs_*`, `vm_*`, `zone_*`, `wq_*`, `trace_*`.
- ABI-width typedefs are defined explicitly (`u8/u16/u32/u64`, `__le*`, `__be*`, `size_t`, `ptrdiff_t`, `ktime_t`, `dma_addr_t`, `phys_addr_t`), which is critical for BPF CO-RE and packed firmware structs.
- Large storage / firmware / driver layouts dominate the latter half: MegaRAID and MPT3SAS families (`adapter_t`, `adapter_t___2`, `mraid_device_t`, `MPT3SAS_ADAPTER`, `MR_*`, `MPI2_*`, `MPI25_*`, `MPI26_*`), plus SCSI host state via `Scsi_Host`.
- Networking scheduler structures are also present: `Qdisc`, `Qdisc_ops`, `Qdisc_class_ops`, `sk_buff_head`, `qdisc_skb_head`, and stats structs.

Dependencies and integration role:
- The chunk depends heavily on forward declarations plus compiler layout controls like `__attribute__((packed))` and `__attribute__((mode(byte)))`.
- Many structs are layered on earlier typedefs and kernel primitives (`list_head`, locks, atomics, `device`, `work_struct`, `completion`, `wait_queue_head_t`), so this header acts as a single flattened dependency surface.
- In practice, this kind of header is the compile-time contract between BPF probes and live kernel memory layouts, especially for storage, networking, MM, perf, and PCI tracing.

Risks:
- This is layout-sensitive code. Packed structs, unions, bitfields, endian-tagged fields, and descriptor formats are easy to misuse if a probe assumes the wrong kernel version or field interpretation.
- Generator collision suffixes like `___2` indicate renamed duplicates, so enum names are not always semantically clean; use values and surrounding context carefully.
- Very large driver structs such as `MPT3SAS_ADAPTER`, `MR_PD_INFO`, `MR_FW_RAID_MAP_*`, and request/reply descriptor unions are especially fragile for CO-RE field access.
- The chunk is only a partial view of the file, so relationships outside this range should not be assumed.

Study notes:
- For LoongArch-specific tracing, start with `perf_event_loongarch_regs` and the opcode enums; they are the clearest architecture hooks in this slice.
- For storage probes, focus on the MegaRAID / MPI / MPT3SAS request, reply, RAID-map, and adapter structs; they expose most of the firmware-driver boundary.
- For traffic-control or networking scheduler work, `Qdisc` and `Qdisc_ops` are the key integration structs in this chunk.
- Prefer tracing stable top-level fields and enums over deep packed protocol members unless exact firmware ABI decoding is required.

### Chunk 4: `chunk-2ae3c37099ff-00004-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

This chunk is a partial type catalog from `vmlinux.h`, dominated by layout-sensitive kernel structs rather than executable logic. Its purpose is to expose kernel/driver type layouts to BPF/libbpf tooling on LoongArch so probes can read fields directly. The visible span mixes subsystem-private storage/controller definitions with broad kernel/UAPI structs, so it is valuable as a schema source, not as a handwritten API.

- Important symbols: the first large block is MPI2/MPT3SAS messaging and config layout, including `Mpi2ConfigRequest_t`, `Mpi2ConfigReply_t`, `Mpi2IOCInitRequest_t`, `Mpi2SCSIIORequest_t`, `Mpi2SCSIIOReply_t`, `Mpi2RaidActionRequest_t`, `Mpi2ReplyDescriptorsUnion_t`, `Mpi2RequestDescriptorUnion_t`, and `_MPI2_SYSTEM_INTERFACE_REGS`. These are packed request/reply/register layouts for SAS/RAID HBAs and are highly ABI-sensitive.
- Important symbols: later blocks expose common tracing targets such as `__sk_buff`, `acpi_device` and many ACPI table/resource structs, AppArmor/audit structs, DRM/AST graphics objects (`drm_connector`, `drm_crtc`, `drm_device`, `ast_device`), ATA/AHCI objects (`ata_port`, `ata_device`, `ahci_host_priv`), and block layer objects (`bio`, `block_device`, `blk_mq_hw_ctx`, `blkcg`, `bfq_*`).
- Configuration/layout details: many structs use `__attribute__((packed))`, flexible array members (`[0]`), anonymous unions, bitfields, and arch-sized integral types. Names like `U32___2` and `hdmi_audio_infoframe___2` suggest autogenerated collision-avoidance aliases; they should be treated as generator artifacts, not semantic abstractions.
- Dependencies: this chunk relies heavily on prior typedefs/enums/macros not shown here, such as `U8/U16/U64`, `atomic_t`, `list_head`, `work_struct`, many enum tags, and subsystem-specific types. It also uses many forward declarations to break cycles, so understanding a given struct often requires finding the earlier full definition elsewhere in the same header.
- Integration role: for libbpf-tools, these definitions let BPF programs compile against concrete kernel type layouts and CO-RE/BTF metadata. The driver-private structs widen observability beyond stable UAPI, enabling tracing of storage, graphics, power, ACPI, and block internals.
- Risks: none of these layouts should be treated as stable across kernel versions/configs/architectures. Packed protocol structs and register blocks are binary-interface critical; internal kernel structs are even more fragile because field order, padding, and existence can change. The chunk is especially risky for direct field-offset assumptions in scripts that are not protected by BTF/CO-RE.
- Study notes: read this chunk by subsystem, not top-to-bottom. The MPI2 block follows a clear “request/reply/config page/descriptor/register” pattern. The rest is best approached as a lookup table for traceable kernel objects: networking (`__sk_buff`), security (`aa_*`, `audit_*`), display (`drm_*`, `ast_*`), storage transport (`ata_*`, `ahci_*`), and block I/O (`bio`, `blk_*`, `bfq_*`).

### Chunk 5: `chunk-2ae3c37099ff-00005-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

This chunk is a generated kernel type mirror, not hand-written logic. Its purpose is to expose LoongArch kernel BTF-derived layout information to `libbpf`/BPF programs so CO-RE relocations and typed field access can compile against concrete kernel structs.

Important visible symbol groups:
- Network driver and packet path types: `bnx2_*`, `napi_struct`, `sk_buff`, `sock`, `xdp_md`, `xdp_buff`, `bpf_sock*`, `sk_msg*`, `sk_reuseport_*`, `bpf_nf_ctx`.
- Core BPF kernel ABI/types: `bpf_map`, `bpf_map_ops`, `bpf_prog`, `bpf_prog_aux`, `bpf_link`, `bpf_link_ops`, `bpf_verifier_env`, `bpf_reg_state`, `bpf_ctx_convert`, `union bpf_attr`, `bpf_insn`, `bpf_insn_aux_data`, `bpf_ringbuf`, `bpf_struct_ops*`, `btf`, `btf_type`, `btf_record`.
- LoongArch-specific execution context: `user_pt_regs`, `pt_regs`, `bpf_user_pt_regs_t`, `bpf_perf_event_data`.
- Filesystem/storage-heavy ABI surfaces: large `btrfs_*` families, block-layer helpers, `buffer_head`, queue/clock/cgroup structs, plus assorted subsystem structs (`cfg80211_*`, `clk_*`, `cgroup_*`, NFS callback structs).

Dependencies and integration role:
- This header depends on kernel layout stability only through BTF/CO-RE semantics; it encodes offsets, bitfields, unions, zero-length/flexible arrays, and nested subsystem structs exactly as emitted for the target kernel/arch.
- BPF tools include headers like this so probe programs can read fields from live kernel objects (`sk_buff`, `sock`, `task_struct`-adjacent contexts, verifier structures, filesystem metadata) without local kernel headers.
- `bpf_ctx_convert` is especially important: it documents the mapping between program-visible BPF contexts and internal kernel context types across many `BPF_PROG_TYPE_*` variants.

Risks / ABI sensitivity:
- Extremely layout-sensitive: bitfields (`iphdr`, `sk_buff`, many flags structs), anonymous unions, zero-length arrays, and packed structs (`btrfs_*`, `btf_header`, protocol structs) will break consumers if this header and runtime kernel diverge.
- Architecture-specific register structs (`pt_regs`, `user_pt_regs`) are LoongArch-only; cross-arch reuse is unsafe.
- The file exposes internal kernel-only types such as `bpf_verifier_env`, `bpf_prog_aux`, and many filesystem internals. BPF code should treat these as read-only layout references, not stable APIs.
- Massive subsystem breadth increases compile surface and makes it easy to accidentally rely on internal fields that vary across kernel versions.

Study notes:
- Read this as an ABI catalog. Focus on the structs your BPF program actually touches, not the entire file.
- For networking tools, start with `sk_buff`, `sock`, `xdp_*`, `bpf_sock_*`, and `bpf_ctx_convert`.
- For tracing/introspection tools, `pt_regs`, `bpf_perf_event_data`, `bpf_link`, `bpf_prog`, `btf`, and verifier-related structs are the highest-value anchors.
- For storage/filesystem tools, the visible `btrfs_*` ioctl/on-disk/in-memory structs show both user ABI and deep kernel layout, but only the former should be assumed broadly stable.

### Chunk 6: `chunk-2ae3c37099ff-00006-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

This is a generated kernel type header, not executable logic. In `libbpf-tools`, its role is to expose LoongArch kernel BTF-derived layouts so BPF programs can compile against concrete kernel structs and use CO-RE relocations. This chunk is a mid-file slice covering a very broad swath of kernel ABI surface rather than one subsystem implementation.

Important symbols in this slice are the struct definitions that form stable or semi-stable observation points for BPF:
- Kernel object/model types: `device`, `device_node`, `device_link`, `dev_pm_ops`, `config_item`, `config_group`, `configfs_*`, `ctl_table*`, `dentry`, `cred`.
- Scheduling/power types: `cpufreq_driver`, `cpufreq_policy`, `cpuidle_device`, `cpuidle_driver`, `cpuset`, `devfreq*`, `em_perf_*`.
- Crypto and DMA families: `crypto_*`, `dma_buf*`, `dma_fence*`, `dma_device`, `dma_chan`, `dma_map_ops`.
- Graphics/display ABI: large `drm_*` family including `drm_driver`, `drm_file`, `drm_framebuffer`, `drm_connector*`, `drm_crtc*`, `drm_plane*`, `drm_gem_object`, `drm_gpuvm*`.
- Networking/admin ABI: `ethtool_*`, `ethnl_*`, `devlink_*`, `dst_entry`, `dst_ops`.
- Storage/filesystem/driver-facing structs: `dm_*`, `dio*`, `dquot*`, `efi*`, `ehci_*`, `dwc2_*`, `e1000_*`, `dw_i2c_dev`.

Dependencies are entirely on kernel-declared types and callback conventions. Many structs embed other kernel core types (`list_head`, `rb_node`, `kobject`, `work_struct`, `mutex`, `spinlock_t`, `completion`, `wait_queue_head_t`) and expose callback tables via function pointers (`*_ops`, `*_funcs`). That makes this header a dependency aggregator for BPF-side field access, not an implementation dependency graph in the normal C sense.

Integration role: this file lets BPF tooling inspect or attach to kernel subsystems using exact field offsets for the target architecture/kernel build. The suffix-disambiguated names such as `console___2`, `controller___2`, `e1000_hw___2`, `e1000_hw___3`, and `dentry__safe_trusted` show BTF name collision handling and “safe” synthetic views. Those names matter because BPF code must reference the exact generated identifier, not the conceptual kernel type name.

Risks:
- Layout drift across kernel versions is the main hazard; even small field reorderings can break non-CO-RE assumptions.
- This file is architecture- and build-specific; using the LoongArch header for another target would be invalid.
- The many `compat_*`, ioctl, and protocol structs (`dm_ioctl`, `drm_mode_*`, `ethtool_*`, `efi_*`) are ABI-sensitive; packing, endianness markers (`__be*`, `__le*`), and flexible arrays must be treated exactly.
- Duplicate/suffixed type names can confuse readers and code generation if you assume upstream source names instead of generated BTF names.
- Because this is only a partial chunk, subsystem coverage here is broad but incomplete; relationships to helpers/macros/enum values elsewhere in the header are not visible.

Study notes:
- Read this as a type catalog. Group by subsystem rather than linearly.
- Prioritize structs with callback tables and externally visible ABIs; those are the most useful anchors for tracing and BPF probes.
- When writing BPF against this header, confirm whether a field lives on the base type or one of the suffixed variants.
- Pay attention to embedded synchronization primitives and list/rb-tree members; they often indicate lifetime and traversal patterns even when function bodies are absent.

### Chunk 7: `chunk-2ae3c37099ff-00007-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

**Purpose**
This chunk is a generated kernel type layout header, not handwritten logic. It exposes LoongArch kernel struct/union/typedef definitions so libbpf/BPF code can compile against concrete kernel data layouts. The visible slice is especially heavy on networking, filesystems, device/input subsystems, HID/I2C, and RDMA/Infiniband objects.

**Important symbols and configuration**
Key families visible here:
- `ethtool_*`, `flow_dissector_*`, `flow_rule`, `flow_action_*`: NIC feature control, RSS/RXNFC, classifier/offload, packet key extraction.
- `fib_*`, `fib6_*`, `flowi*`, `if*`, `icmp*`, `igmp*`, `inet*`: IPv4/IPv6 routing, rules, nexthops, socket corking/bind state, multicast and ICMP protocol metadata.
- `ext2_*`, `ext4_*`, `fscrypt_*`, `fsverity_*`, `fs_context*`, `file_*`: on-disk filesystem formats plus in-memory VFS/ext{2,4} state, encryption and verity metadata.
- `fanotify_*`, `fsnotify_*`, `event_*`, `trace_*`, `ftrace_*`: fs notification, tracing, event trigger, and ring-buffer-facing structs.
- `fb_*`, `gpio_*`, `hid_*`, `i2c_*`, `hda_*`, `hwmon_*`: user/kernel ABI and driver-facing device model structs for framebuffer, GPIO, HID, I2C, HDA audio, hwmon.
- `ib_*`, `rdma_*`: the RDMA/Infiniband core object model, especially `ib_device_ops`, `ib_qp`, `ib_cq`, `ib_mr`, `ib_pd`, `ib_port_attr`.
- Core memory/layout-sensitive primitives show up throughout: `folio`, `page`, `callback_head`, `list_head`, `rb_root`, `xarray`, `work_struct`, `timer_list`.

Notable layout patterns:
- Extensive use of flexible arrays / zero-length tails: `data[0]`, `entries[0]`, `rule_locs[0]`, etc.
- Bitfields and packed wire/on-disk structs: e.g. `flow_dissector_mpls_lse`, `icmpv6_nd_ra`, `fileIdentDesc`, `hid_descriptor`.
- Endianness-annotated scalars: `__le*`, `__be*`, which matter for raw field interpretation in tracing tools.

**Dependencies**
This chunk depends on many kernel-wide types that are only referenced here by name or forward declaration, such as `struct net_device`, `struct inode`, `struct super_block`, `struct sk_buff`, `struct bio`, `struct pci_dev`, `struct input_dev`, `struct phy_device`, `struct ib_uobject`, plus enums and typedefs defined elsewhere in the same generated header. It also relies on kernel synchronization/container primitives and architecture-sized integer typedefs.

**Integration role**
Within `libbpf-tools`, this header serves as the BTF-derived schema for CO-RE style field access. Tools do not call functions here; they depend on exact field names, offsets, nesting, and signedness when reading kernel memory from BPF programs. The breadth of visible structs suggests this header supports tracing across NICs, routing, storage/filesystems, device drivers, and RDMA with one architecture-specific type database.

**Risks**
- High ABI sensitivity: field order, padding, bitfields, and flexible-array placement must match the target kernel exactly.
- Arch specificity: this is LoongArch-specific generated output; reusing assumptions on another architecture is unsafe.
- Version drift: structs like `ext4_sb_info`, `ib_device_ops`, `fib6_info`, `hid_device`, and `igb_adapter` are large and historically change across kernel releases.
- Partial-view hazard: many referenced enums, constants, and companion structs are outside this chunk, so semantic interpretation is incomplete even when layout is visible.
- BPF study risk: on-disk structs (`ext4_super_block`, `ext2_inode`, UDF descriptors) and in-memory structs (`ext4_inode_info`, `inet_connection_sock`, `ib_device`) coexist here; confusing them would lead to wrong tracing assumptions.

**Study notes**
- Treat this file as a layout catalog, not an implementation file.
- For BPF work, focus on stable anchor structs in your target path, then trace only the fields you actually need through nested members.
- Be cautious with:
  - bitfields,
  - packed protocol/on-disk records,
  - flexible-array tails,
  - unions that alias multiple protocol or subsystem views.
- The large subsystem clusters worth separate follow-up study from this chunk are:
  - network flow classification/offload,
  - ext4 + fscrypt/fsverity internals,
  - RDMA object lifecycle via `ib_device_ops`,
  - driver-facing device structs like `igb_adapter`, `hid_device`, and `gpio_chip`.

### Chunk 8: `chunk-2ae3c37099ff-00008-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

**Purpose**
This chunk is part of a very large kernel type mirror for LoongArch. The file is header-only and consists almost entirely of `struct`, `union`, and callback table definitions. In practice, this kind of `vmlinux.h` is used by BPF/libbpf tooling as an ABI/type description layer so BPF programs can reference kernel data layouts without including in-tree kernel headers directly.

**Important symbols and configuration**
The visible region is dominated by subsystem type layouts rather than executable logic:

- Networking and socket diagnostics:
  `inet_diag_*`, `inet_hashinfo`, `request_sock`, `inet_request_sock`, `inet_timewait_sock`, `ipv6_pinfo`, `ipv6_stub`, `ipv6_bpf_stub`, `ip_tunnel*`, `ip6_tnl*`, `ip6t_*`, `ip_mc_list`, `ip_sf_*`.
- `io_uring` core ABI and internals:
  `io_uring_sqe`, `io_uring_cqe`, `io_ring_ctx`, `io_kiocb`, `io_submit_state`, `io_wq`, `io_uring_params`, `io_sqring_offsets`, `io_cqring_offsets`, `io_uring_probe`, `io_uring_restriction`, `io_uring_buf*`.
- I/O and memory-mapped filesystem helpers:
  `iomap`, `iomap_iter`, `iomap_ops`, `iomap_dio`, `iomap_writepage_ctx`, `iomap_ioend`.
- IOMMU and fault handling:
  `iommu_ops`, `iommu_domain`, `iommu_domain_ops`, `iommu_group`, `iommu_fault*`, `iopf_group`, `iopf_queue`.
- Interrupt/IRQ framework:
  `irq_chip`, `irq_desc`, `irq_domain`, `irq_chip_generic`, `irq_affinity*`, `irqaction`.
- Filesystem and journaling:
  `inode_operations`, `journal_s`, `journal_superblock_s`, `jbd2_*`, `isofs_*`.
- KVM/LoongArch virtualization:
  `kvm`, `kvm_vcpu`, `kvm_run`, `kvm_arch`, `kvm_vcpu_arch`, `loongarch_ipi`, `loongarch_eiointc`, `loongarch_pch_pic`, `loongarch_csrs`.
- LoongArch instruction/JIT representations:
  `union loongarch_instruction`, per-format bitfield structs, `jit_ctx`, `jit_data`.
- Loongson/graphics/platform support:
  `loongson2_*`, `lsdc_*`, `ttm_*`, GPIO/I2C/RTC/PCI helpers.
- NIC and storage driver ABI-heavy structs:
  extensive `ixgbe_*`, `megasas_*`, `mii_*`, `mdio_*`.

Notable ABI-facing layouts in this chunk are `io_uring_sqe`, `io_uring_params`, `kvm_run`, `iommu_fault`, `ipc64_perm`, `loop_info64`, and several driver command descriptors (`ixgbe_aci_desc`, `megasas_*_frame`).

**Dependencies**
Everything here depends on other kernel types being defined elsewhere in the same generated header: `struct file`, `struct sock`, `struct sk_buff`, `struct net`, `spinlock_t`, `atomic_t`, `list_head`, `callback_head`, `timespec64`, `net_device`, `drm_*`, `bio`, `task_struct`, and many enum/typedef aliases. This chunk is therefore not standalone source; it is one slice of a complete kernel type universe.

**Integration role**
For `bcc/libbpf-tools`, this file is the architecture-specific contract between BPF-side code and kernel memory layout. The networking, `io_uring`, KVM, IRQ, and driver structs exposed here are exactly the kinds of objects tracing tools might read in probes. The LoongArch-specific instruction and KVM structs are especially relevant for architecture-specific tracing or JIT inspection.

**Risks**
- Layout fragility: these structs are kernel-version specific. Any consumer that assumes offsets or field presence outside CO-RE-style relocation support is brittle.
- Bitfields and packed structs: `io_uring_sqe`, LoongArch instruction formats, networking headers, and firmware command descriptors are easy to misread across compiler/arch boundaries.
- Internal-only types: many definitions are kernel internals, not stable UAPI. Using them in BPF probes can silently break across kernel updates.
- Flexible arrays and zero-length arrays are common here; tooling must not assume fixed trailing storage.
- Callback tables (`*_ops`) expose behavior shape but not implementation; the chunk gives signatures, not guarantees.

**Study notes**
- Treat this file as schema, not logic.
- For tracing-oriented study, the highest-value clusters in this chunk are:
  `io_uring_*`, `kvm_*`, `iommu_*`, `inet_diag_*`, `ipv6_*`, `irq_*`, `ixgbe_*`, `megasas_*`.
- For LoongArch-specific work, focus on:
  `union loongarch_instruction`, `jit_ctx`, `kvm_vcpu_arch`, `loongarch_eiointc`, `loongarch_ipi`, `loongarch_pch_pic`, `loongarch_vdso_*`.
- For ABI boundaries, distinguish kernel-internal mirrors from true user-visible layouts:
  examples of user-visible/UAPI-shaped structs here include `io_uring_*` request/offset structs, `kvm_run`, `loop_info64`, `iwreq`, `ip6t_*`, and `ipc*_perm`.

### Chunk 9: `chunk-2ae3c37099ff-00009-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

This chunk is a generated kernel BTF header slice for LoongArch, not handwritten library logic. Its purpose is to give libbpf/eBPF programs exact C type layouts for CO-RE field access against the target kernel. The visible range is an alphabetic mid-file segment spanning major kernel subsystems rather than one cohesive feature.

Important symbols and visible clusters:
- VM/MM and VFS internals: `mm_walk`, `vma_munmap_struct`, `mmap_state`, `mmu_gather`, `mmu_notifier_*`, `mnt_namespace`, `mount`, `mountpoint`, `module`.
- Networking core and per-netns state: `net`, `netns_ipv4`, `netns_ipv6`, `netns_nf`, `netns_xfrm`, `net_device`, `net_device_ops`, `netdev_queue`, `netdev_rx_queue`, `neigh_table`, `neighbour`, `packet_type`, `netlink_*`, `nexthop` / `nh_*`.
- Transport/protocol state: large `mptcp_*` families, `nf_conn*`, `nf_hook_*`, `nf_logger`, `ndisc_*`.
- Storage and driver-facing ABI structs: `nvme_command`, `nvme_completion`, `nvme_ctrl`, `nvme_dev`, `nvme_ns*`, `nvmf_*`, `nvmem_*`, `mpt3_*`, `mvs_*`, `mvumi_*`.
- NFS/NFSD/RPC/XDR: dense client/server state such as `nfs_client`, `nfs_server`, `nfs_inode`, `nfs4_*`, `nfsd4_*`, `rpc_task`, `xdr_stream`, `svc_fh`.

Dependencies and integration role:
- Almost every type depends on other kernel-private structs, enums, typedefs, and fixed-width endianness types (`__le*`, `__be*`, `u32`, `spinlock_t`, `list_head`, etc.) defined elsewhere in the same generated header.
- eBPF programs include this file to compile against kernel layouts without manually reproducing them. The chunk is especially relevant for tracing low-level kernel networking, filesystem, mount, module, and storage activity.
- Because this is LoongArch-specific `vmlinux.h`, the layouts reflect one kernel build/config/arch combination.

Risks:
- Extremely ABI-sensitive: field order, bitfields, flexible arrays, and padding are kernel-version dependent. Any probe that hardcodes offsets outside CO-RE relocation support is fragile.
- Many types here are internal-only and unstable across kernels, especially `net_device`, `netns_*`, `module`, `nfs4_*`, `nfsd4_*`, and `nvme_*`.
- This chunk is partial, so some referenced types/functions/enums are only forward-declared here; interpretation must stay limited to visible layouts.
- Duplicated anonymous/unionized layouts and bitfields in generated output can be hard to map back to original kernel headers.

Study notes:
- Treat this file as a layout catalog, not behavior documentation.
- For research, group by subsystem rather than reading linearly: networking (`net*`, `nf*`, `nd*`, `nh*`), NFS (`nfs*`, `nfsd*`, `rpc*`, `xdr*`), storage (`nvme*`, `nvmem*`, `mpt3*`, `mvs*`, `mvumi*`), and memory/mount/module state.
- Focus on structs actually consumed by the BPF tools in this repo; most of this chunk is ambient type coverage generated from kernel BTF.

### Chunk 10: `chunk-2ae3c37099ff-00010-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux.h` (partial chunk)

**Purpose**
This is a generated kernel type header for the LoongArch target, exposing BTF-derived struct/union layouts to BPF/libbpf tooling. The visible chunk is not executable logic; it is ABI surface: field order, bitfields, flexible arrays, packed records, and ops-table signatures that BPF programs may rely on for CO-RE field access.

**Important symbols / configuration**
Visible definitions span many kernel subsystems, which is the main signal here:
- USB/host controller: `ohci_hcd`, `ohci_regs`, `ohci_roothub_regs`
- OverlayFS: `ovl_*` family such as `ovl_fs`, `ovl_inode`, `ovl_entry`, `ovl_fh`
- 9P: `p9_client`, `p9_conn`, `p9_req_t`, `p9_trans_module`
- Packet sockets / networking rings: `packet_sock`, `packet_fanout`, `packet_ring_buffer`, `tpacket_*`
- Memory/page management: `page_pool`, `page_pool_params*`, `zone`, `pglist_data`, `scan_control`
- PCI / platform / reset / regmap: `pci_dev`, `pci_driver`, `pci_host_bridge`, `platform_device`, `platform_driver`, `reset_control*`, `regmap*`
- PHY / phylink: `phy_device`, `phy_driver`, `phylink`, `phylink_mac_ops`, `phylink_pcs_ops`
- Perf / PMU tracing: `perf_event_attr`, `perf_event`, `perf_buffer`, `pmu`
- Procfs / pid / namespaces: `proc_dir_entry`, `proc_ops`, `proc_inode`, `pid`, `pid_namespace`
- Scheduler / RCU: `rq`, `sched_class`, `sched_entity`, `rcu_state`, `rcu_node`, `rcu_data`
- RPC/RDMA/RDS: `rpc_clnt`, `rpc_xprt`, `rdma_cm_id`, `rds_connection`, `rds_message`
- Storage / transport / driver models: `request`, `request_queue`, `sas_task`, `sas_ha_struct`, `power_supply`, `rtc_device`, `pwm_chip`

Patterns worth noting:
- Heavy use of callback tables (`*_ops`, `*_driver`, `*_function_template`) means these structs encode kernel interface contracts, not just data.
- Many flexible arrays (`foo[0]`) and packed records (`__attribute__((packed))`) are ABI-sensitive.
- Numerous bitfields (`unsigned int ...: 1`, etc.) make layout/compiler/arch details important for readers.

**Dependencies**
- Depends on the broader generated `vmlinux.h` type graph: many referenced types are only forward-declared in this chunk (`struct net_device`, `struct device`, `struct bpf_prog`, `struct task_struct`, etc.).
- Depends on kernel configuration and exact kernel build that produced the BTF. Presence of types such as `phylink`, `page_pool`, `perf_event`, `rpc_xprt`, `rds_*` reflects enabled subsystems/features in that kernel.
- LoongArch-specific ABI matters for alignment and some user-visible structs like `sigcontext`, `ucontext`, `plt_entry`.

**Integration role**
In `libbpf-tools`, this file is typically included by BPF C sources so CO-RE relocations can resolve kernel field offsets/types at build/load time. The chunk is especially relevant for tracing tools that inspect:
- networking (`packet_sock`, `page_pool`, `phy_device`, `phylink`, `rpc_xprt`, `rds_*`)
- storage/block (`request`, `request_queue`, `sas_*`)
- scheduling/perf (`rq`, `sched_entity`, `perf_event`)
- filesystem/proc (`ovl_*`, `proc_*`, `pid_*`)

**Risks**
- Version drift: any BPF code that assumes a field exists or has stable semantics can break across kernel versions despite CO-RE handling offsets.
- Bitfields, packed structs, and flexible arrays are fragile to interpret manually and easy to misuse in BPF.
- This header is architecture- and kernel-build-specific; copying assumptions to another arch or kernel is unsafe.
- The chunk is partial and ends mid-`scrub_stripe`, so no complete-file guarantees should be inferred from what is shown.

**Study notes**
- Treat this file as generated ABI metadata, not handwritten subsystem design.
- For research, focus on the specific structs a tool reads, then trace only the fields actually accessed.
- Ops tables (`pci_ops`, `phy_ops`, `proc_ops`, `rpc_xprt_ops`, `sched_class`) are useful landmarks for subsystem boundaries and kernel callback flow.
- Flexible-array and union-heavy structs here often represent wire formats, variable-length kernel objects, or per-subsystem extensibility points.

### Chunk 11: `chunk-2ae3c37099ff-00011-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

Purpose: this is a generated kernel type mirror for LoongArch, used by `libbpf-tools` BPF programs to compile against kernel BTF/CO-RE layouts. This chunk is not algorithmic code; it is a dense ABI/type surface covering many kernel subsystems.

Important symbols/configuration:
- Storage/filesystems: `scrub_ctx`, `send_ctx`, many `scsi_*`/`sg_*` types, `squashfs_*`, `super_block`, `super_operations`.
- Networking/protocols: `sctp_*` families (`sctp_association`, `sctp_chunk`, `sctp_transport`, `sctp_sock`), `sk_buff` helpers, `softnet_data`, `sock_*`.
- Security/LSM/seccomp: `seccomp*`, `security_hook_list`, huge `union security_list_options`, SELinux types (`selinux_state`, `sidtab`, `task_security_struct`).
- Scheduler/task state: `task_struct`, `thread_struct`, `signal_struct`, `taskstats`, `task_group`.
- Device/driver frameworks: `spi_controller`, `spi_mem_op`, `sfp*`, `stmmac_*`, `tb_*` (Thunderbolt), `tc_*` qdisc/offload structs.
- ABI/wire-layout-sensitive items are marked by bitfields, flexible arrays, and `__attribute__((packed))` types such as `sctp_paddrparams`, `sctp_signed_cookie`, Thunderbolt DROM/XDomain headers.

Dependencies:
- Nearly every definition depends on core kernel primitives already declared elsewhere in the header: `list_head`, `spinlock_t`, `mutex`, `atomic_t`, `refcount_t`, `work_struct`, `timer_list`, `sk_buff`, `device`, `inode`, `file`, `net_device`.
- Many structs embed function-pointer vtables (`*_ops`, `*_template`, `target_type`, `scsi_host_template`, `stmmac_ops`, `svc_xprt_ops`), showing subsystem entry points that BPF code may observe indirectly.

Integration role:
- Provides compile-time field/type knowledge for tracing tools that inspect kernel memory safely with CO-RE relocations.
- This slice especially enables observability of storage I/O, networking/SCTP flows, seccomp/LSM state, scheduling/task metadata, and NIC/driver internals.

Risks:
- These are internal kernel layouts, not stable source APIs. Direct offset assumptions are fragile without CO-RE.
- Bitfields, flexible arrays (`[0]`), packed structs, and unions make cross-version/arch interpretation error-prone.
- `task_struct`, `security_hook_list`, `stmmac_priv`, `tb_switch`, and `sctp_association` are especially large and volatile; partial field reads are safer than broad struct mirroring in BPF logic.
- Generated `vmlinux.h` can drift from the runtime kernel if not regenerated from matching BTF.

Study notes:
- Treat this chunk as a map of probe-able state, not business logic.
- Prioritize anchor structs by subsystem: `scsi_device`/`scsi_cmnd`, `sctp_association`/`sctp_chunk`, `seccomp_filter`, `task_struct`, `spi_controller`, `stmmac_priv`, `tb_switch`, `tc_action`.
- Vtable structs (`*_ops`, `*_template`) identify subsystem behavior boundaries; state-holder structs identify what a probe can read.
- Separate kernel-internal state structs from user/kernel ABI carriers like `snd_*` ioctl payloads, `statx`, `signalfd_siginfo`, `sg_io_hdr`, and `tc_*_offload` payloads.

### Chunk 12: `chunk-2ae3c37099ff-00012-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

This chunk is a generated kernel type header segment for the `loongarch` target. Its purpose is to expose concrete kernel data layouts, enums, unions, callbacks, and trace record structs to BPF/libbpf-side code that needs compile-time visibility into kernel ABI details. The visible slice is dominated by large families of kernel subsystem structs rather than executable logic.

Important symbols in this chunk cluster into a few clear domains. Traffic control types include `tcf_chain`, `tcf_proto`, `tcf_proto_ops`, `tcf_exts`, `tcf_block_ext_info`, `tcf_qevent`, and several action structs like `tcf_mirred` and `tcf_pedit`; these describe classifier chains, action extension state, and callback hooks for qdisc/filter pipelines. TCP/networking coverage is extensive: `tcp_sock`, `tcp6_sock`, `tcp_info`, `tcp_options_received`, `tcp_skb_cb`, `tcphdr`, `tcp_request_sock_ops`, TCP-AO/MD5 key material (`tcp_ao_key`, `tcp_md5sig_key`, `tcp_key`), fast open structs, TLS offload/runtime structs (`tls_context`, `tls_sw_context_rx`, `tls_sw_context_tx`, `tlsdev_ops`), and packet ring buffer structs such as `tpacket2_hdr`, `tpacket3_hdr`, `tpacket_req3`. Platform/control subsystems also appear: thermal management (`thermal_zone_device`, `thermal_cooling_device`, `thermal_trip`, governors/ops), throttling/block I/O (`throtl_data`, `throtl_grp`), timekeeping (`timekeeper`, `timer_base`, `tick_sched`, `time_namespace`), and misc userspace ABI structs like `termios`, `termios2`, `tm`, and `timezone`.

A major integration role of this slice is trace/ftrace event layout exposure. It defines tracing core types such as `trace_array`, `trace_buffer`, `trace_event_call`, `trace_event_class`, `trace_event_file`, `trace_event_fields`, `trace_event_functions`, then an enormous set of `trace_event_data_offsets_*` descriptors and matching `trace_event_raw_*` payload structs. Those pairs encode dynamic-string/data location metadata (`__data_loc_*`) and the concrete record layout consumed by tracing infrastructure and BPF readers. The quantity of generated event structs suggests this header is intended to let tools inspect many kernel tracepoints without importing kernel-private headers directly.

Dependencies are entirely kernel-internal and structural. Almost every type depends on previously defined kernel primitives such as `list_head`, `hlist_node`, `callback_head`, `mutex`, `spinlock_t`, `refcount_t`, `sk_buff`, `net_device`, `sock`, `module`, `device`, `delayed_work`, and many subsystem enums. Many members are pointers to forward-declared opaque types, which indicates this header is about layout compatibility, not ownership or implementation. Flexible array members (`[0]`, `[1]`, `__data[0]`) and bitfields are common, which matters for consumers parsing raw memory or trace records.

Risks are mostly ABI and interpretation risks. Because this is architecture- and kernel-build-specific layout data, any mismatch between the running kernel and this `vmlinux.h` can silently corrupt BPF field reads. The dense use of bitfields, anonymous unions, flexible arrays, callback signatures, and embedded synchronization primitives makes manual reasoning error-prone. The tracepoint structs in particular require respecting `__data_loc_*` indirection rather than treating strings/blobs as inline fields. `tcp_sock` and `trace_event_raw_*` layouts are especially high-risk because they are large, performance-sensitive, and commonly change across kernel versions.

Study notes: read this file as an ABI catalog, not as handwritten subsystem code. For actual analysis, group by prefix: `tcf_*` for traffic control, `tcp_*`/`tls_*`/`tpacket_*` for networking, `thermal_*` for thermal control, `time*`/`timer*`/`tick*` for timekeeping, and `trace_*` for tracing. When a BPF program references one of these structs, confirm the exact member path and whether the target field is a pointer, bitfield, or dynamic data location token.

### Chunk 13: `chunk-2ae3c37099ff-00013-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

This chunk is a large autogenerated type snapshot from kernel BTF for the LoongArch target. It contains no executable logic; its value is ABI/layout fidelity for libbpf CO-RE and tracepoint decoding. The visible slice is dominated by kernel-internal struct/union/typedef declarations, especially tracepoint payloads and XFS internals.

**Purpose**
- Provide compile-time type layouts for BPF programs/tools without including live kernel headers.
- Preserve exact field order, packing, flexible-array usage, and bitfields needed for CO-RE relocation and trace event parsing.

**Important symbol clusters**
- `struct trace_event_raw_*`: payload layouts for many tracepoints across subsystems such as socket/networking, SPI/SMBus, RPC/SUNRPC (`svc_*`, `xprt_*`, `xs_*`), timers/workqueues, XDP, XFS, USB/xHCI, and thermal/power events.
- Tracing infrastructure: `trace_export`, `trace_probe_event`, `tracepoint`, `tracer`, `tracer_flags`, `trace_uprobe`, `tracefs_*`, `trace_probe_log`, `traceprobe_parse_context`.
- Device/kernel runtime objects: large families for `tty_*`, `uart_*`, `udp_*`, `usb_*`, `virtio_*`, `vxlan_*`, `worker*`, `wiphy*`, `xdp_*`, `xfrm_*`.
- XFS-heavy region:
  - On-disk/layout-sensitive types: `xfs_dsb`, `xfs_sb`, `xfs_dinode`, `xfs_agf`, `xfs_agi`, `xfs_agfl`, `xfs_dir*`, `xfs_attr*`, `xfs_acl*`, `xfs_dqblk`.
  - In-core/runtime types: `xfs_inode`, `xfs_buf`, `xfs_btree_cur`, `xfs_group`, `xfs_dquot`, `xfs_cil`, `xfs_log_item`, `xfs_da_state`, `xfs_defer_pending`.
  - Log intent/done items: `xfs_attri/attrd_*`, `xfs_bui/bud_*`, `xfs_cui/cud_*`, `xfs_efi/efd_*`, `xfs_icreate_item`.

**Dependencies visible in this chunk**
- Relies on many earlier definitions not shown here: `struct trace_entry`, `struct net_device`, `struct inode`, `struct file`, `struct sk_buff`, `enum xfs_group_type`, `xfs_*` scalar typedefs, kernel lock/list primitives, and numerous subsystem enums.
- Uses forward declarations heavily, which is normal for this monolithic generated header.

**Integration role**
- Tracepoint structs map raw kernel event records to field layouts a BPF program can read.
- Core kernel-object structs let CO-RE programs introspect live kernel memory when attaching kprobes/fentry/raw tracepoints.
- Filesystem/network/USB/virtio types make the header a single architecture-specific schema for many libbpf tools, not just one subsystem.

**Risks**
- This is kernel-build-specific. Field order, presence, and padding can drift across kernel versions/configurations even on the same architecture.
- Many layouts are internal, not stable UAPI. Pointer fields and nested kernel objects are especially unstable.
- `__data_loc_*` fields in trace events are encoded offsets/length metadata, not direct pointers.
- Zero-length/flexible arrays (`char __data[0]`, `... [0]`) and `__attribute__((packed))` types are ABI-sensitive and easy to mis-handle.
- Endianness-marked fields (`__be*`, `__le*`) matter for on-disk/network structures, especially XFS, USB, virtio, and VXLAN/XFRM.
- The chunk ends mid-`xfs_trans_resv`, so the final XFS resource table is incomplete in this view.

**Study notes**
- Separate trace payload structs from infrastructure structs: the former are what BPF programs usually read directly.
- For XFS, distinguish on-disk metadata structs (`xfs_dinode`, `xfs_dsb`, directory/attr block headers) from in-memory operational structs (`xfs_inode`, `xfs_buf`, `xfs_btree_cur`).
- UAPI-adjacent structs in this chunk include `uffdio_*`, `usbdevfs_*`, `virtio_blk_config`, `xdp_mmap_offsets`; most others are kernel-private implementation details.
- If researching BPF usability, the highest-value symbols here are the `trace_event_raw_*` families plus `tracepoint`/`trace_probe_event`/`trace_uprobe`.

### Chunk 14: `chunk-2ae3c37099ff-00014-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

This chunk is part of an auto-generated `vmlinux.h` for LoongArch, exposing kernel BTF-derived type layouts to libbpf/BPF programs. It contains declarations only, not executable logic. The visible region is a dense ABI surface covering XFS internals, xHCI/USB, AF_XDP/XSK, xtables/netfilter, compression/storage subsystems, and a very large set of BTF helper and trace callback typedefs.

Important symbols and configuration:
- XFS state/logging types dominate the first half: `struct xfs_mount`, `xfs_perag`, `xfs_quotainfo`, `xfs_trans`, `xlog`, `xlog_in_core`, `xlog_rec_header`, `xfs_refcount_intent`, `xfs_rmap_intent`, and many related log-format structs. These are layout-critical for tracing filesystem allocation, reflink, quota, log recovery, and transaction state.
- USB/xHCI host-controller layouts are present: `xhci_hcd`, `xhci_ring`, `xhci_segment`, `xhci_interrupter`, `xhci_port`, `xhci_virt_device`, `union xhci_trb`. These matter for BPF programs that inspect controller state or trace USB transfer internals.
- Networking/XDP surfaces include `xsk_buff_pool`, `xsk_queue`, `xsk_map`, `xt_match`, `xt_target`, `xt_table`, plus many callback typedefs for BPF helper entrypoints.
- Storage/compression/memory-management support types include `xz_dec`, `zpool`, `zs_pool`, `zspage`, `zswap_pool`, `zstd_ctx`, and related structs.
- Binary-layout-sensitive constructs appear throughout: `__attribute__((packed))` on `xfs_parent_rec`, anonymous unions/enums, bitfields, and flexible/zero-length arrays such as `rui_extents[0]`, `devs[256]`, `ic_bvec[0]`, `entries[0]`.

Dependencies visible in the chunk are almost entirely kernel-private foundational types: `list_head`, `xarray`, `spinlock_t`, `atomic_t`, `atomic64_t`, `mutex`, `work_struct`, `delayed_work`, `wait_queue_head_t`, `completion`, `bio`, `device`, `inode`, `sk_buff`, `usb_hcd`, and many forward-declared subsystem structs. This confirms the file’s role as a flattened type universe rather than a modular header with normal include boundaries.

Integration role:
- In `libbpf-tools`, `vmlinux.h` is the compile-time schema that lets BPF C code reference kernel structs and helper/tracing signatures without including in-kernel headers.
- The enormous block of `typedef`s such as `btf_bpf_*` and `btf_trace_*` is especially relevant to tracing/probing tools: it preserves function prototype information for helpers, kfuncs, and tracepoints so BPF programs can type-check accesses against the target kernel ABI.
- The XFS and xHCI layouts suggest this header supports tools that introspect deep subsystem internals, not just stable UAPI structs.

Risks:
- This file is architecture- and kernel-build-specific. Any mismatch between the runtime kernel BTF and this generated header can break CO-RE assumptions or make field offsets invalid.
- Internal kernel structs here are unstable by nature; many are not UAPI and can change across kernel versions.
- Partial visibility matters: this chunk shows many referenced types only as forward declarations, so conclusions should stay at layout/interface level rather than behavior.
- Zero-length arrays, packed structs, and bitfields are especially sensitive for tooling that assumes C layout portability.

Study notes:
- Treat this file as generated ABI metadata, not hand-maintained source.
- For BPF research, prioritize the structs actually dereferenced by tools; the majority of declarations here are support surface.
- The XFS trace typedef block is a useful map of observable filesystem events and can guide which tracepoints or kfunc families the repository may target elsewhere.
- When auditing compatibility, compare field names/layouts here against the running kernel’s BTF rather than against upstream kernel headers.

### Chunk 15: `chunk-2ae3c37099ff-00015-of-00015`

## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

This chunk is the tail of a large kernel-facing header. Its purpose here is to expose BTF-compatible type aliases and BPF-visible kernel symbol prototypes so libbpf/BPF programs can compile against LoongArch kernel layouts and callable kfuncs without including in-kernel headers directly.

Important symbols and configuration visible in this chunk:
- Large families of `typedef` function-pointer aliases such as `btf_trace_xfs_*`, `btf_trace_xhci_*`, `btf_trace_xlog_*`, `btf_trace_xprt_*`. These encode trace/BTF callback signatures for filesystem, USB/xHCI, logging, and RPC subsystems.
- Generic callback typedefs like `device_iter_t`, `parse_pred_fn`, `pcm_transfer_f`, `rpc_action`, `task_work_func_t`, `xfs_btree_query_range_fn`, `xprt_switch_find_xprt_t`. These mirror kernel callback ABI shapes used by tracing or verifier-aware BPF interactions.
- Forward declarations for opaque kernel structs near the end, such as `struct bpf_iter`, `struct creds`, `struct landlock_ruleset_attr`; these reduce dependency fan-out while still allowing pointer-typed references.
- `#ifndef BPF_NO_KFUNC_PROTOTYPES` gates the exported BPF kfunc declarations.
- `#ifndef BPF_NO_PRESERVE_ACCESS_INDEX` with `#pragma clang attribute pop` closes a preserve-access-index region, which matters for CO-RE field access stability.
- `#endif /* __VMLINUX_H__ */` confirms this is the file terminus.

Dependencies and integration role:
- Depends on many kernel types already defined earlier in the same header: `struct cgroup`, `struct bpf_dynptr`, `struct task_struct`, `struct xdp_md`, `struct sock`, `struct xfs_*`, `struct xhci_*`, and many scalar typedefs.
- The `extern ... __weak __ksym;` declarations form the BPF kfunc import surface. Visible groups include:
  - memory/object management: `bpf_arena_*`, `bpf_obj_*`, `bpf_percpu_obj_*`
  - cgroup/task refs: `bpf_cgroup_*`, `bpf_task_*`, `bpf_task_under_cgroup`
  - CPU masks: `bpf_cpumask_*`
  - crypto and signature helpers: `bpf_crypto_*`, `bpf_verify_pkcs7_signature`
  - dynptr and iterator APIs: `bpf_dynptr_*`, `bpf_iter_*`
  - intrusive containers and ref mgmt: `bpf_list_*`, `bpf_rbtree_*`, `bpf_refcount_acquire_impl`
  - execution/context helpers: `bpf_cast_to_kern_ctx`, `bpf_rdonly_cast`, `bpf_throw`, `bpf_session_*`
  - networking/XDP helpers: `bpf_sk_assign_tcp_reqsk`, `bpf_sock_destroy`, `bpf_xdp_*`
  - scheduler/IRQ/RCU helpers: `bpf_local_irq_*`, `bpf_preempt_*`, `bpf_rcu_read_*`
  - exported TCP congestion-control helpers: `cubictcp_*`, `tcp_*`
- In practice this header is an ABI bridge: BPF programs include it so verifier-checked programs can name kernel structs, callback signatures, and kfuncs consistently.

Risks:
- This surface is tightly coupled to a specific kernel/BTF snapshot and architecture path (`loongarch`); mismatches can break CO-RE assumptions or kfunc availability.
- `__weak __ksym` declarations imply optional symbol presence; code using them must tolerate kernel-version differences.
- The callback typedef volume is high and signatures are exacting; small type mismatches would fail verifier checks or compilation.
- Because this is only the final chunk, actual struct layouts and macro context for many referenced types are outside the visible excerpt.

Study notes:
- Read this as an exported kernel ABI catalog, not handwritten business logic.
- The most useful anchors are the kfunc families and the preprocessor guards, since they show what BPF programs are allowed to call and under which compile-time modes.
- When researching users of this header, look for direct calls to the visible kfunc names and for typed hook declarations using the `btf_trace_*` aliases.
