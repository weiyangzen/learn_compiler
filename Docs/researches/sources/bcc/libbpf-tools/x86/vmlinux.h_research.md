# Research: sources/bcc/libbpf-tools/x86/vmlinux.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bcc/libbpf-tools/x86/vmlinux.h`
Chunk count: 14

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bcc/libbpf-tools/x86/vmlinux.h/chunk-d674d3718b50-00001-of-00014_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bcc/libbpf-tools/x86/vmlinux.h/chunk-d674d3718b50-00002-of-00014_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bcc/libbpf-tools/x86/vmlinux.h/chunk-d674d3718b50-00003-of-00014_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bcc/libbpf-tools/x86/vmlinux.h/chunk-d674d3718b50-00004-of-00014_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bcc/libbpf-tools/x86/vmlinux.h/chunk-d674d3718b50-00005-of-00014_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bcc/libbpf-tools/x86/vmlinux.h/chunk-d674d3718b50-00006-of-00014_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bcc/libbpf-tools/x86/vmlinux.h/chunk-d674d3718b50-00007-of-00014_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bcc/libbpf-tools/x86/vmlinux.h/chunk-d674d3718b50-00008-of-00014_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bcc/libbpf-tools/x86/vmlinux.h/chunk-d674d3718b50-00009-of-00014_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bcc/libbpf-tools/x86/vmlinux.h/chunk-d674d3718b50-00010-of-00014_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bcc/libbpf-tools/x86/vmlinux.h/chunk-d674d3718b50-00011-of-00014_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bcc/libbpf-tools/x86/vmlinux.h/chunk-d674d3718b50-00012-of-00014_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/bcc/libbpf-tools/x86/vmlinux.h/chunk-d674d3718b50-00013-of-00014_research.md` |
| 14 | 3407872-3442026 | `Docs/researches/chunks/sources/bcc/libbpf-tools/x86/vmlinux.h/chunk-d674d3718b50-00014-of-00014_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d674d3718b50-00001-of-00014`

## `sources/bcc/libbpf-tools/x86/vmlinux.h`

Purpose: this is a generated kernel ABI/header snapshot for x86 BPF tooling. In this chunk it provides preprocessor setup plus a very large catalog of kernel enums and enum typedefs, making kernel constants and selected type names available to BPF-side C code without depending on in-tree kernel headers at build time.

Important symbols/configuration:
- Header guard `__VMLINUX_H__`.
- `#pragma clang attribute push(__attribute__((preserve_access_index)), apply_to = record)` behind `BPF_NO_PRESERVE_ACCESS_INDEX`: key CO-RE setup so record field accesses remain relocatable.
- BPF helper-style attributes:
  - `__ksym` for `.ksyms` section placement.
  - `__weak` for weak symbols.
  - `__bpf_fastcall` gated by `__has_attribute(bpf_fastcall)`.
- The rest of the chunk is almost entirely enum space imported from the kernel ABI surface: BPF (`BPF_*`, `BTF_*`, `XDP_*`), networking/netlink/rtnetlink (`IFLA_*`, `RTM_*`, `NDA_*`, `TCP_*`, `UDP_*`, `XFRM_*`), storage (`ATA_*`, `AHCI_*`, `NVME_*`, `EXT4_*`), scheduler/mm/irq flags, trace/eventfs constants, audio/ACPI/device-driver constants, and some third-party/internal codec enums (`ZSTD_*`, `BIT_DStream_status`, `inflate_mode`, etc.).
- Visible typedef enums include ABI-relevant names such as `BIT_DStream_status`, `ZSTD_ErrorCode`, `phy_interface_t`, `socket_state`, `ext4_iget_flags`, which means consumers may rely on exact enum names, not just raw constants.

Dependencies:
- Compiler-side dependency on Clang attribute handling for CO-RE/BPF compilation.
- Semantic dependency on the kernel version/BTF snapshot this file was generated from; constant values and enum membership reflect that snapshot.
- No direct includes are visible in this chunk; it is intentionally self-contained data for downstream BPF program compilation.

Integration role:
- Serves as the “kernel view” for `bcc/libbpf-tools` BPF programs on x86.
- Bridges userspace BPF source to kernel ABI details: enums, flags, ioctl numbers, netlink attributes, protocol IDs, and subsystem-specific constants.
- Because this is `vmlinux.h`, it is likely included broadly by tool-side BPF C sources rather than edited or consumed manually per subsystem.

Risks:
- Kernel-version drift: values and available enums are snapshot-specific, so mismatches against the running kernel can produce subtle behavioral or CO-RE issues.
- Namespace pollution/collision risk is high: many short identifiers appear (`true`, `false`, `none`, `day`, `month`, `year`, duplicated `Opt_*` families). Including this header alongside unrelated headers/macros can create conflicts.
- The file is clearly generated and enormous; manual edits are brittle and likely to be overwritten.
- This chunk is only a partial view. It shows many constants but not the later struct definitions that CO-RE field access usually depends on, so analysis here is limited to constants/attributes.

Study notes:
- Treat this as generated ABI data, not hand-maintained source.
- When researching a tool failure, search this file for the exact enum/flag used by the BPF program and verify it matches the intended kernel subsystem contract.
- The most important part of the chunk for BPF behavior is the early attribute setup; the bulk enum content mainly supports compile-time symbol/value resolution.
- If a program depends on one of these constants across kernels, check whether the consuming code uses feature detection or assumes fixed values, because this header alone does not provide compatibility logic.

### Chunk 2: `chunk-d674d3718b50-00002-of-00014`

## `sources/bcc/libbpf-tools/x86/vmlinux.h`

This chunk is a generated kernel interface header segment dominated by `enum` declarations and a few enum typedef aliases. It serves as a numeric-symbol catalog for kernel-visible constants rather than executable logic. The visible slice spans many subsystems: ACPI, ATA/block, audit, BPF/BTF, cgroups, CPU hotplug, DRM/i915, DMA, ethtool, fs/fsnotify, io_uring, IOMMU, netdev/netfilter, KVM, MEI, wireless/mac80211, and more.

Important symbols in this slice are the ABI-shaped enum families rather than individual algorithms. The densest and most integration-critical area is BPF: `enum bpf_attach_type`, `bpf_cmd`, `bpf_func_id`, `bpf_map_type`, `bpf_prog_type`, `bpf_reg_type`, `bpf_return_type`, `bpf_type_flag`, `btf_field_type`, and `btf_kfunc_hook` define helper IDs, map/program kinds, verifier type tags, and BTF/kfunc metadata. Other high-value ABI groups include `io_uring_op` / `io_uring_register_op`, `drm_*` and `intel_*` display/GPU enums, `ethtool_*` link and module enums, `ieee80211_*` / `mac80211_*` protocol constants, `iommu_*`, `kvm_*`, `netdev_*`, and `ip_conntrack_*`. A few enums carry explicit size constraints via `__attribute__((mode(byte)))`, which matters for layout/ABI-sensitive consumers.

Dependencies visible in the chunk are minimal and C-level: plain enum support, occasional GCC-style attributes, and typedef aliases such as `gro_result_t`, `irqreturn_t`, and `netdev_tx_t`. There are no functions, macros, or local logic here; the dependency is primarily on downstream code using these symbolic constants consistently with the kernel snapshot this header was generated from.

Integration role: this file is effectively a frozen kernel-schema snapshot for code that wants compile-time names for kernel enum values. In a libbpf-tools context, these constants let BPF-side or companion C code refer to kernel states, helper IDs, attach points, trace categories, device/link flags, and protocol values without manually redefining them. The breadth of subsystems shown indicates this header is shared infrastructure, not feature-specific code.

Risks in this chunk come from version-coupling and aliasing. Many enums expose kernel-version-sensitive IDs; examples include rapidly evolving BPF attach/helper IDs, io_uring opcodes, wireless EIDs, and Intel/DRM platform enums. The file also contains duplicate-value aliases and compatibility names (`BPF_PROG_RUN = 10`, `BPF_MAP_TYPE_CGROUP_STORAGE_DEPRECATED = 19`, `HK_TYPE_* = 2`, many DRM/Intel aliases), so code must not assume one-to-one name/value mapping. Since this is generated data, manual edits would be fragile and likely overwritten. For study, treat it as a reference table: focus on subsystem clusters relevant to the tool you are reading, and use the enum families to infer which kernel APIs or tracepoints surrounding code is expected to interact with.

### Chunk 3: `chunk-d674d3718b50-00003-of-00014`

## `sources/bcc/libbpf-tools/x86/vmlinux.h`

This chunk is a large mid-file slice of an x86 `vmlinux.h` kernel type dump. Its purpose is to provide C-visible kernel ABI/type information for BPF/libbpf tooling: enum constants, typedef aliases, bitfields, packed layouts, and selected kernel structs needed at compile time. The content is declarative rather than behavioral; it mirrors kernel headers/BTF so BPF-side code can name kernel symbols with matching layouts.

Important visible symbol groups:
- Networking/protocol enums dominate the first half: netfilter (`nf_*`), NFS/NFSv4 (`nfs_*`, `nfs4_*`), netlink/wireless (`nl80211_*`, `nla_policy_validation`, `nlmsgerr_attrs`), routing/XFRM (`rt*`, `rtnetlink_groups`, `xfrm_*`), TCP/UDP/SKB/XDP (`tcp_*`, `udp_*`, `skb_drop_reason`, `xdp_*`), and qdisc/TC (`tc_*`, `Qdisc`, `Qdisc_ops`, `Qdisc_class_ops`).
- Core kernel state/VM/perf enums are also present: page and VM accounting (`pageflags`, `vm_event_item`, `vm_fault_reason`, `zone_*`), scheduler/workqueue/runtime PM (`wq_*`, `worker_*`, `rpm_*`), perf (`perf_*`), and security/mitigation state (`spectre_*`, `retbleed_*`, `ssb_*`, `srso_*`).
- Storage/device-facing structs and enums include SCSI (`Scsi_Host`, `scsi_*`), block MQ (`blk_mq_tag_set`), EFI runtime/table structs, DVD/auth structs, Realtek descriptor/register structs (`RxDesc`, `TxDesc`, `rtl_*`), and compression state for LZ4/ZSTD (`LZ4_streamDecode_t`, `ZSTD_DCtx`, `ZSTD_DDict`).
- Primitive ABI aliases are extensive: fixed-width integer aliases, endian-tagged types (`__le*`, `__be*`), kernel typedefs (`pid_t`, `size_t`, `ktime_t`, `dma_addr_t`), and small wrapper structs like `kuid_t`, `kgid_t`, `refcount_t`, `atomic_t`.

Dependencies and integration role:
- The file depends on compiler support for GNU C extensions used throughout this chunk: bitfields, flexible/zero-length arrays, packed structs, `__attribute__((mode(byte)))`, and anonymous unions/structs.
- Type interlinking is heavy even in this slice: `Qdisc` references `sk_buff`, `Qdisc_ops`, `netdev_queue`; `device` embeds `kobject`, `mutex`, `dev_pm_info`; `Scsi_Host` embeds `device`, `blk_mq_tag_set`, `completion`; compression structs depend on earlier enum/types such as `blockType_e`, `ZSTD_frameType_e`, `ZSTD_dStage`.
- In practice this header is the glue layer between BPF C sources and a specific kernel’s BTF/layouts. The path under `libbpf-tools/x86` suggests architecture-specific build use for x86-targeted tracing tools.

Risks:
- Version fragility is the main risk. Many items here are internal kernel enums/structs, not stable UAPI. Tools compiled against one `vmlinux.h` may miscompile or misread fields on kernels with drifted layouts or enum values.
- This chunk mixes architecture-sized aliases (`long`, pointers, `size_t`) with packed/on-wire structs and bitfields, so correctness depends on x86 data model and exact compiler layout rules.
- Several structs are only partially meaningful without surrounding definitions from other chunks (`blockType_e`, `ZSTD_*` enums, forward-declared kernel structs). Any study or edits must trace those definitions rather than guessing.
- Zero-length arrays and anonymous unions indicate generated/header-mirroring code, not hand-maintained API design; manual edits are high-risk and likely to desynchronize from source kernel metadata.

Study notes:
- Treat this file as generated ABI inventory, not logic to refactor.
- When reading BPF programs that include it, focus on the specific enum family or struct actually referenced; the bulk of this chunk is background type surface.
- Pay attention to layout-sensitive constructs: bitfields in EFI/DVD/IO-APIC structs, descriptor structs like `RxDesc`/`TxDesc`, and embedded synchronization primitives in `device`, `Qdisc`, and `Scsi_Host`.
- For wireless/network tooling, `nl80211_*`, `skb_drop_reason`, `xdp_*`, and `Qdisc` definitions are likely the highest-value portions of this slice.

### Chunk 4: `chunk-d674d3718b50-00004-of-00014`

## `sources/bcc/libbpf-tools/x86/vmlinux.h` (chunk `d674d3718b50-00004-of-00014`)

**Purpose**
This chunk is a generated kernel type mirror for x86, exposing layout-accurate declarations used by BPF/libbpf tooling. It is not algorithmic code; its value is ABI fidelity: struct sizes, field offsets, bitfields, packed attributes, zero-length/flexible array members, and callback signatures that let eBPF programs and loader-side CO-RE logic refer to kernel objects safely.

**Important symbols and configuration surface**
- BPF-facing execution contexts and UAPI:
  - `struct __sk_buff`, `struct xdp_md`, `struct xdp_buff`, `struct bpf_sock_ops`, `struct sk_msg_md`, `struct bpf_flow_keys`, `union bpf_attr`, `struct bpf_map`, `struct bpf_array`, `struct bpf_htab`, `struct bpf_dtab`, `struct bpf_prog_array`, `struct bpf_iter_*`, `struct bpf_reg_state`, `struct bpf_func_state`, `struct bpf_insn_aux_data`.
  - `struct bpf_ctx_convert` is especially important: it maps BPF program types to corresponding kernel-side context structs, which is central to verifier/runtime context translation.
- ACPI and firmware/table ABI:
  - Large families of `acpi_*` structs model AML objects, namespace nodes, resources, device state, GPE state, PCI roots, processor power/perf, and table headers such as `acpi_table_fadt`, `acpi_table_madt`, `acpi_table_dmar`, `acpi_table_nhlt`, `acpi_table_rsdp`.
  - AML resource encoding is mirrored separately via `union aml_resource` and `struct aml_resource_*`, distinct from parsed `struct acpi_resource_*`.
- Storage/block/IO path:
  - `struct address_space`, `struct inode`, `struct file`, `struct block_device`, `struct bio`, `struct bio_vec`, `struct bio_set`, `struct blk_mq_*`, `struct blkcg*`, `struct backing_dev_info`.
  - ATA/AHCI stack is represented in depth: `struct ahci_host_priv`, `struct ata_host`, `struct ata_port`, `struct ata_link`, `struct ata_device`, `struct ata_port_operations`.
- Crypto API:
  - `struct crypto_alg`, `struct aead_alg`, `struct ahash_alg`, `struct akcipher_alg`, async request wrappers, and instance/spawn types.
- Networking packet/kernel state:
  - `struct sk_buff`, `struct iphdr`, `struct udphdr`, `struct xfrm_skb_cb`, `struct bpf_sk_lookup`.
- x86 boot/CPU/kernel ABI:
  - `struct boot_params`, `struct setup_header`, `struct pt_regs`, APIC-related structs, CPUID cache topology structs, and several boot protocol packed layouts.
- Graphics/media/display:
  - Intel/i915 and display BIOS-related layouts appear heavily: `struct drm_mm_node`, `struct i915_active`, `struct bdb_*`, eDP/MIPI tables, displayport sideband reply/request unions.

**Dependencies and relationships visible here**
- Heavy use of forward declarations (`struct device`, `struct net_device`, `struct pci_dev`, `struct page`, `struct bpf_prog`, etc.) keeps this header self-contained while preserving pointer types.
- Many structs compose kernel-generic primitives declared elsewhere in the same header set: `list_head`, `rb_node`, `mutex`, `spinlock_t`, `work_struct`, `callback_head`, `refcount_t`, `atomic_t`.
- BPF map/program metadata depends on BTF types: `struct btf`, `struct btf_type`, `struct btf_record`, `struct bpf_attach_target_info`, `struct bpf_core_*`.
- ACPI object model is layered:
  - namespace/value representation: `acpi_namespace_node`, `union acpi_operand_object`, `union acpi_parse_object`
  - runtime execution state: `acpi_walk_state`, `union acpi_generic_state`
  - firmware tables/resources: `acpi_table_*`, `acpi_resource_*`, `aml_resource_*`
- Storage path relationships are explicit:
  - `file -> address_space -> inode`
  - `bio -> block_device -> gendisk/request_queue`
  - `blk_mq_ctx/hw_ctx/tags/ops` reflect the multiqueue request path.

**Integration role**
- For libbpf tools, these declarations enable CO-RE relocations and verifier-compatible field access without shipping kernel headers from the target machine.
- Because this is `x86/vmlinux.h`, layouts such as `pt_regs`, boot structs, bitfields, and packed firmware tables are architecture-sensitive and likely consumed by x86-specific tracing tools.
- The chunk spans both kernel-internal and UAPI-like layouts, suggesting the generated header is used for probes that cross subsystem boundaries: networking, block IO, ACPI/power, ATA, graphics, and BPF internals.

**Risks**
- Layout fragility is the main risk:
  - packed structs (`__attribute__((packed))`) and bitfields must match the target kernel exactly;
  - zero-length arrays and flexible tails (`[0]`) are common and easy to misuse in manual code;
  - duplicated-looking layout variants such as `sk_buff`/BPF context pairs can be confused if a tool mixes kernel and BPF-side views.
- This chunk contains many function-pointer tables (`ata_port_operations`, `blk_mq_ops`, `crypto_*_alg`, ACPI callbacks). These are useful for type completeness but not safe to treat as stable behavioral contracts across kernel versions.
- Several types are subsystem-private internals rather than stable UAPI. Any BPF program depending on exact internal fields beyond CO-RE-safe access is version-sensitive.

**Study notes**
- Read this file as a type database, not business logic.
- The most practically relevant areas for libbpf research in this chunk are:
  - BPF verifier/runtime metadata (`bpf_reg_state`, `bpf_func_state`, `bpf_insn_aux_data`, `bpf_core_*`)
  - BPF map/link/iterator ABIs (`bpf_map`, `union bpf_attr`, `bpf_iter_*`)
  - packet contexts (`__sk_buff`, `xdp_md`, `sk_msg_md`, `bpf_sock_ops`)
  - x86 register/boot ABI (`pt_regs`, `boot_params`, `setup_header`)
- When using these types, prioritize field-name/offset access patterns and note which structs are kernel-side mirrors versus BPF program context wrappers.

### Chunk 5: `chunk-d674d3718b50-00005-of-00014`

## `sources/bcc/libbpf-tools/x86/vmlinux.h`

This chunk is a generated kernel type snapshot, not handwritten logic. It provides layout-accurate `struct`/`union` definitions used by `libbpf-tools`/BPF code to compile against kernel BTF and perform CO-RE-style field access. The dominant role here is ABI description: field names, offsets, bitfields, flexible arrays, padding, and packed attributes.

Important symbol clusters visible in this slice:
- eBPF core/runtime: `bpf_map_ops`, `bpf_prog`, `bpf_prog_aux`, `bpf_link_info`, `bpf_link_ops`, `bpf_ringbuf`, `bpf_local_storage*`, `bpf_struct_ops*`, `bpf_trampoline`, `bpf_uprobe*`, `bpf_xdp_link`.
- eBPF verification/BTF metadata: `bpf_verifier_env`, `bpf_verifier_state*`, `bpf_kfunc_*`, `btf`, `btf_type`, `btf_member`, `btf_record`, `btf_kind_operations`, `btf_verifier_env`.
- Networking/wireless control plane: large `cfg80211_*` family, `cfg80211_ops`, `wiphy`, `cfg80211_registered_device`, request/response structs for scan/auth/assoc/AP/WoWLAN/PMSR/NAN.
- Resource control and scheduler-facing kernel objects: `cgroup*`, `css_set`, `cpuset`, `cpufreq_*`, `cpuidle_*`, `cpuinfo_x86`, `cpu_entry_area`, `cfs_rq`.
- Kernel compatibility and userspace ABI mirrors: many `compat_*` syscall/ioctl structs, `cdrom_*`, `ethtool_*`, `cmsghdr`, `clone_args`.
- Generic device/model infrastructure: `device*`, `dev_pm_*`, `devlink_*`, `bus_type`, `class_*`, `component_*`, `console`.

Dependencies are entirely on kernel-declared primitive types and forward declarations already present in the header: `struct file`, `struct net_device`, `struct module`, `enum nl80211_*`, `spinlock_t`, `raw_spinlock_t`, `refcount_t`, `wait_queue_head_t`, `work_struct`, `callback_head`, and many others. This file integrates by exposing enough kernel layout information for BPF-side code generation; it does not implement subsystem behavior.

Key risks:
- Layout drift: because this is an x86 kernel snapshot, field availability/order/bitfields can differ across kernel versions and architectures.
- ABI sensitivity: `__attribute__((packed))`, anonymous unions, bitfields, and flexible arrays like `foo[0]` mean even small edits/regeneration differences are significant.
- Large padding regions (`long: 64;`) indicate alignment preservation; they should be treated as opaque, not semantically meaningful.
- Partial-view hazard: this chunk defines data shapes only; behavior of verifier, cfg80211 ops, cgroup transitions, or device PM cannot be derived from this file alone.

Study notes:
- For BPF research, start with `bpf_prog`, `bpf_prog_aux`, `bpf_map_ops`, `bpf_verifier_env`, and `btf`; they encode the main verifier/runtime/BTF relationships.
- For tracing/attachment paths, follow `bpf_link_info`, `bpf_tracing_link`, `bpf_trampoline`, `bpf_uprobe_multi_link`, and `bpf_perf_link`.
- For wireless control paths, `cfg80211_ops` plus `wiphy`/`cfg80211_registered_device` are the central integration surfaces.
- Treat this header as generated binary-interface scaffolding; authoritative behavior lives in subsystem `.c` files, not here.

### Chunk 6: `chunk-d674d3718b50-00006-of-00014`

## `sources/bcc/libbpf-tools/x86/vmlinux.h`

This chunk is part of an auto-generated kernel type header used by libbpf/BPF tools for CO-RE-style field access. It contains no executable logic; its value is the exact C layout of kernel structs, unions, bitfields, flexible-array tails, and callback tables as seen on the target x86 kernel build.

**Purpose**
- Exposes kernel ABI/layout information to BPF-side C code and related tooling.
- Lets probes refer to subsystem internals by field name/offset instead of hand-maintained offsets.
- This slice is broad rather than cohesive: it captures many subsystem types emitted from kernel BTF.

**Important symbols and layout patterns**
- Device-mapper/block layer: `dm_*`, `dispatch_rq_data`, `dm_table`, `dm_target`, `dm_ioctl`, `elevator_*`.
- DMA and memory sharing: `dma_async_tx_descriptor`, `dma_device`, `dma_buf`, `dma_buf_ops`, `dma_resv`, `sg_table`, `iommu_domain`, `dmar_*`.
- DRM/display core: `drm_device`, `drm_mode_config`, `drm_connector`, `drm_crtc`, `drm_plane`, `drm_framebuffer`, `drm_dp_aux`, `drm_dp_mst_*`, `drm_bridge`, `drm_panel`, HDMI/DP infoframe structs, DSC structs.
- Intel graphics internals: large `drm_i915_*`, `intel_display`, `intel_uncore`, `drm_i915_private`, GEM/TTM objects, OA/perf, display power/DPLL/CDCLK state.
- Networking and NICs: `napi_struct`, `e1000_*`, `ethtool_*`, flow dissector structs, failover types.
- Filesystems/storage: extensive `ext4_*` on-disk and in-memory metadata, `dx_*` directory indexing, FAT boot/cache structs.
- USB/serial/platform: `ehci_*`, `uart_port`, `dw_dma_*`, `exar8250_*`, `earlycon_*`.
- Kernel plumbing: `eventpoll`/`epoll`, `eventfd_ctx`, `efi*`, `Elf32_*`/`Elf64_*`, tracing/event trigger types.
- Layout-sensitive details to watch:
  - Flexible arrays: `foo[0]` appear throughout (`dm_stat_shared`, `drm_i915_query_*`, `ext4_xattr_inode_array`, etc.).
  - Packed/on-disk structs: `__attribute__((packed))` on EDID/DSC/ELF/EFI-related wire formats.
  - Bitfields and anonymous unions are common, especially in DRM/i915, HDMI, ethtool, ext4, and E1000 descriptors.
  - Many structs are callback vtables (`*_ops`, `*_funcs`) rather than data payloads.

**Dependencies**
- Heavy dependence on kernel core types not defined in this slice: `struct device`, `struct file`, `struct inode`, `struct bio`, `struct net_device`, `struct pci_dev`, `struct task_struct`, etc.
- Uses many kernel enums/typedefs/macros that must exist elsewhere in `vmlinux.h`: `dma_cookie_t`, `blk_opf_t`, `ktime_t`, `i915_reg_t`, `ext4_fsblk_t`, `__le32`, `__be16`, `u32`, `sector_t`, and many subsystem enums.
- Function-pointer members tie these structs to subsystem dispatch contracts, but implementations are not present here.

**Integration role**
- For BPF tools, the most relevant use is safe field reads from kernel memory when tracing block I/O, DRM/i915, networking, ext4, DMA, or device-mapper paths.
- The presence of both on-disk/wire structs and in-memory runtime structs means the file supports both runtime introspection and decoding of binary kernel-owned formats.
- This chunk is especially useful for tools targeting graphics (`drm_*`, `drm_i915_*`), storage (`dm_*`, `ext4_*`), and NIC telemetry (`e1000_*`, `ethtool_*`).

**Risks**
- These layouts are kernel-build-specific. Any BPF program relying on exact field presence/order must expect cross-kernel drift.
- Many visible structs are too deep or pointer-rich for naïve BPF dereference chains; verifier limits and invalid lifetime assumptions are real risks.
- Flexible-array tails and packed structs are easy to misread if code assumes normal alignment.
- Several subsystems expose internal driver-private state (`drm_i915_private`, `ext4_sb_info`, `e1000_adapter`); those are not stable UAPI and are higher-risk trace targets.

**Study notes**
- Treat this as a type index, not as readable subsystem documentation.
- Best way to study this chunk is by subsystem clusters:
  - `dm_*` for device-mapper I/O flow and target tables.
  - `dma_*`/`dma_buf_*`/`iommu_*` for memory movement and sharing.
  - `drm_*` then `drm_i915_*` for display stack layering from generic DRM to Intel-private state.
  - `e1000_*` + `ethtool_*` for NIC runtime/config/state reporting.
  - `ext4_*` for separation between on-disk format (`ext4_super_block`, `ext4_inode`, dir/extent/xattr structs) and in-memory state (`ext4_inode_info`, `ext4_sb_info`).
- For BPF research, prioritize runtime structs over vtables and over large private driver objects unless the probe point clearly needs them.

### Chunk 7: `chunk-d674d3718b50-00007-of-00014`

## `sources/bcc/libbpf-tools/x86/vmlinux.h`

- **Purpose**: This chunk is a large slice of a monolithic kernel type-layout header. It contains only type declarations, forward declarations, bitfields, and callback signatures; there is no executable logic here. In practice, this kind of `vmlinux.h` content is used as a compile-time view of kernel data structures so low-level tooling can safely name and read kernel fields.

- **Important symbols/configuration visible in this chunk**:
  - **VFS / filesystem ABI**: `file_operations`, `file_system_type`, `fs_context`, `fs_context_operations`, `fs_parameter`, `fs_parameter_spec`, `files_struct`, `fdtable`, `file_lock`, `fstrim_range`, `fiemap`, `fsmap_head`.
  - **Routing / networking core**: `fib_rule`, `fib_rules_ops`, `fib6_info`, `fib6_table`, `fib_info`, `fib_nh_common`, `flowi`, `flowi4`, `flowi6`, `flow_rule`, `flow_action`, `flow_dissector_*`.
  - **Memory management**: `page`, `folio`, `folio_walk`, `follow_pfnmap_args`, `flush_tlb_info`, `page_counter`, `hugetlb_*`.
  - **Tracing / synchronization**: `trace_iterator`, `trace_seq`, `ftrace_event_field`, `futex_q`, `futex_pi_state`, `hrtimer_*`.
  - **Driver/device models**:
    - Intel GPU / DRM: dense `i915_*`, `intel_engine_cs`, `intel_context`, `i915_request`, `i915_vma`, `i915_ggtt`, `i915_perf_stream`, `i915_hdcp_ops`, `i915_hwmon`.
    - Wireless/mac80211: `ieee80211_hw`, `ieee80211_ops`, `ieee80211_vif`, `ieee80211_sub_if_data`, `ieee80211_sta`, `ieee80211_rx_status`, `ieee80211_mgmt`, `wireless_dev`.
    - HID / HDA / I2C: `hid_device`, `hid_driver`, `hda_codec`, `hdac_device`, `i2c_adapter`, `i2c_algorithm`, `i2c_client`.
  - **Bitfield-heavy ABI layouts**: many structs encode flags and packed wire/kernel ABIs, e.g. `fib6_info`, `flow_action_entry`, `ieee80211_rx_status`, `hdcp` message structs, `ghcb_save_area`, `union hsw_tsx_tuning`.

- **Dependencies**:
  - Extensive reliance on kernel primitive/types declared elsewhere: `spinlock_t`, `atomic_t`, `refcount_t`, `list_head`, `hlist_node`, `rb_node`, `work_struct`, `timer_list`, `mutex`, `net_device`, `sk_buff`, `inode`, `super_block`, `device`, `pci_dev`, `drm_*`, `cfg80211_*`, `nla_policy`, `nlmsghdr`, `in6_addr`.
  - Many forward declarations indicate cross-subsystem coupling without full definitions in this chunk.
  - Function-pointer tables (`*_ops`, `file_operations`, `ieee80211_ops`, `hid_ll_driver`, `hc_driver`) are key integration seams.

- **Integration role**:
  - The chunk exposes field offsets and callback table shapes across major kernel subsystems. Tools that include this header can inspect live kernel objects spanning filesystems, networking, tracing, scheduler/timers, GPU, and wireless stacks.
  - The especially broad `i915_*` and `ieee80211_*` coverage suggests this header supports observability/tracing use cases that may touch deep driver internals rather than only stable UAPI structs.

- **Risks / caveats**:
  - This is **layout-sensitive** data. Any kernel-version/config drift can invalidate assumptions about field presence, ordering, padding, flexible arrays, or bitfields.
  - The chunk begins mid-symbol (`_callback`), so the first declaration is incomplete in this excerpt; treat the chunk as partial, not self-contained.
  - Packed structs and protocol structs (`__attribute__((packed))`, HDCP, HBM, 802.11 management/action frames, GHCB) are especially brittle for direct access.
  - Zero-length/flexible-array members (`[0]`) are common; readers must not infer fixed bounds from the declaration alone.
  - Driver-private internals such as `i915_request`, `intel_engine_cs`, `ieee80211_sub_if_data`, and `hid_device` are not stable kernel APIs.

- **Study notes**:
  - Best read this chunk by subsystem, not sequentially. Clear clusters are: VFS, FIB/flow dissector, MM, tracing/futex/hrtimer, Intel i915, HID/HDA/I2C, and mac80211/cfg80211.
  - For BPF/tooling relevance, prioritize structs that combine stable anchors with rich runtime state: `file_operations`, `files_struct`, `fib_rule`, `fib6_info`, `flow_action_entry`, `page`/`folio`, `trace_iterator`, `intel_engine_cs`, `i915_request`, `ieee80211_hw`, `ieee80211_vif`, `ieee80211_sta`, `wireless_dev`.
  - Because there is no behavior here, the value is in understanding ownership graphs and callback surfaces: which structs embed others, which carry pointers into other subsystems, and which ops tables define dispatch boundaries.

### Chunk 8: `chunk-d674d3718b50-00008-of-00014`

## `sources/bcc/libbpf-tools/x86/vmlinux.h`

This chunk is a layout-heavy slice of an auto-generated kernel type header: it contains no executable logic, but a large cross-section of x86 Linux kernel `struct`/`union` definitions that libbpf/BPF-side code can compile against. The visible range spans multiple subsystems, especially networking/IPv6, socket internals, `io_uring`, Intel i915 graphics, Intel IOMMU/IRQ, KVM/x86 virtualization, filesystems, input, journaling, key management, and generic kernel object infrastructure. Its practical purpose is type fidelity: BPF programs and tooling can name kernel types and fields without copying hand-written kernel headers.

Important visible symbols are mostly layout anchors rather than APIs. Networking includes `inet6_dev`, `inet6_ifaddr`, `sock_common`, `sock`, `inet_sock`, `inet_connection_sock`, `ipv6_pinfo`, `ip6_tnl`, `ip_tunnel`, `ip6t_entry`, `ipt_entry`, and protocol hook tables like `ipv6_stub`/`ipv6_bpf_stub`. Async I/O is represented by `io_ring_ctx`, `io_kiocb`, `io_uring_sqe`, `io_uring_params`, `io_uring_buf_ring`, and many opcode-specific payload structs. The i915 portion is especially dense: `intel_crtc_state`, `intel_dp`, `intel_encoder`, `intel_connector`, `intel_gt`, `intel_guc`, `intel_uc`, `intel_memory_region`, and related firmware/state structs dominate the middle of the chunk. Virtualization and hardware management are represented by `intel_iommu`, `iommu_ops`, `irq_desc`/`irq_domain`, `kvm`, `kvm_vcpu`, `kvm_run`, `kvm_x86_ops`, plus `journal_s`, `kernfs_node`, `key`, `loop_device`, and `inode_operations`. Many structs expose function-pointer vtables, bitfields, flexible/zero-length arrays, and nested unions; those are the most ABI-sensitive parts.

Dependencies are entirely type-level and cross-subsystem. Almost every major struct links to other opaque kernel objects through pointers, embedded list nodes, refcounts, locks, timers, work items, and RCU callbacks. Integration role is therefore broad: this header is the “type universe” consumed by BPF/libbpf code, especially CO-RE relocations that match field names and offsets at load time. Risks are mostly binary-layout risks: bitfields, anonymous unions, flexible arrays (`[0]`), cacheline marker fields, and function-pointer members are compiler/kernel-version sensitive; BPF code that hard-depends on exact field presence or nesting can break across kernel releases even when CO-RE handles offset changes. Study notes: treat this file as generated metadata, not hand-maintained logic; when reading BPF programs against it, focus on which fields are actually dereferenced, especially in `sock*`, `io_uring*`, `intel_*`, and `kvm_*` families, and be cautious around fields that look internal-only, transient, or lock-protected.

### Chunk 9: `chunk-d674d3718b50-00009-of-00014`

## `sources/bcc/libbpf-tools/x86/vmlinux.h` (chunk)

**Purpose**  
This chunk is part of a generated `vmlinux.h` BTF header, not handwritten program logic. It serializes kernel type information into C declarations so BPF/libbpf tooling can compile against kernel data structure layouts and function-pointer tables.

**Important symbols and configuration**  
The visible range is a dense run of kernel struct declarations, especially ABI-sensitive ones:
- LSM and hook tables: large `struct lsm_static_call ...[2]` arrays for security hooks (`inode_*`, `socket_*`, `bpf_*`, `perf_event_*`, etc.).
- Core MM/VMA state: `struct mm_struct`, `mm_walk`, `mmap_state`, `mmu_gather`, `mmu_notifier_*`, `mempolicy`, `memblock`, `maple_tree` family (`maple_node`, `maple_range_64`, `ma_state`-related helpers).
- VFS/mount/module state: `vfsmount`, `mount`, `mnt_namespace`, `module`, `module_memory`, `module_attribute`.
- Network core: `net`, `net_device`, `net_device_ops`, `netdev_queue`, `napi_*`, `neigh_*`, `netlink_*`, `packet_sock`, `page_pool`, `nexthop`, `nf_conn*`, `nf_hook_*`.
- Storage/RAID: `mapped_device`, `mddev`, `md_rdev`, `md_personality`, `mdp_superblock_*`.
- Device/bus/mailbox/MDIO/MEI: `mbox_*`, `mdio_*`, `mii_bus`, `mei_*`.
- FS/protocol-heavy state: substantial NFS/NLM/9P definitions (`nfs_*`, `nlm_*`, `p9_*`).
- Binary-layout markers matter throughout: `__attribute__((packed))`, bitfields, unions, zero-length/flexible tails like `data[0]`, `attrs[0]`, `priv[0]`.

**Dependencies**  
These declarations depend on the wider kernel type universe already introduced elsewhere in `vmlinux.h`: primitives (`u32`, `atomic_t`, `spinlock_t`), forward declarations (`struct sock`, `struct inode`, `struct sk_buff`), enums, and callback types. The chunk is dominated by cross-subsystem references rather than standalone definitions.

**Integration role**  
For `bcc/libbpf-tools`, this header is the compile-time bridge between BPF C and live kernel memory layout. The structs here enable:
- CO-RE field/offset relocation against kernel BTF.
- Safe-ish typed access to internal kernel objects from tracing programs.
- Precise interpretation of packed records, hook tables, protocol state, and per-subsystem control blocks.

**Risks**  
- High layout volatility: many structs here are deep kernel internals (`mm_struct`, `net_device`, `module`, NFS state) and are especially likely to drift across kernel versions.
- Architecture specificity: this is the `x86` variant, so offsets/packing are not portable to other architectures.
- Generated-header fragility: flexible arrays, bitfields, anonymous unions, and packed structs are easy to misuse in BPF code if assumptions are too strict.
- Hook/op tables are declarative only: function-pointer presence does not imply safe probeability or stability.

**Study notes**  
- Treat this file as a kernel layout snapshot, not an API contract.
- For BPF research, the most actionable types in this chunk are `mm_struct`, `mount`/`mnt_namespace`, `net`/`net_device`, `netlink_sock`, `nf_conn`, `module`, and RAID/NFS state carriers.
- Prefer reading stable, commonly-used fields over niche embedded internals; deep nested fields here are more likely to break CO-RE assumptions.
- When analyzing a tool that includes this header, use the field names here to map probe reads back to kernel subsystem ownership and expected memory layout.

### Chunk 10: `chunk-d674d3718b50-00010-of-00014`

## `sources/bcc/libbpf-tools/x86/vmlinux.h`

This chunk is a generated slice of `vmlinux.h`, not handwritten program logic. Its purpose is to expose x86 Linux kernel type layouts to libbpf/BPF programs via BTF-derived C declarations. The visible range is dominated by kernel internal structs for PCI/PCIe, PCMCIA, perf, procfs, memory management, regmap, security hooks, RPC, RCU, block/SCSI, networking, and SCTP. In this file, the “API” is the struct layout itself: e.g. `struct pci_dev`, `struct perf_event_attr`, `struct perf_event`, `struct proc_dir_entry`, `struct proto`, `struct proto_ops`, `struct request`, `struct request_queue`, `struct regmap`, `struct regmap_config`, `struct scsi_device`, `struct scsi_host_template`, `struct sctp_association`, `struct sctp_sock`, and `struct security_hook_list`.

Important symbols/configuration in this chunk are the kernel callback tables and ABI-shaping records. Examples include driver ops tables such as `pci_driver`, `pcie_port_service_driver`, `platform_driver`, `phy_driver`, `proc_ops`, `proto_ops`, `rpc_xprt_ops`, `rtc_class_ops`, `rate_control_ops`, `rq_qos_ops`, `scsi_device_handler`, and `scsi_host_template`; event/telemetry structures such as `perf_event_attr`, `perf_event`, `perf_event_mmap_page`, `ring_buffer_per_cpu`, and `printk_ringbuffer`; and subsystem state carriers like `pci_host_bridge`, `pci_sriov`, `phy_device`, `power_supply`, `request_queue`, `scsi_device`, `scsi_disk`, `rpc_clnt`, `rpc_xprt`, `selinux_policy`, and `seccomp_filter`. Dependencies are entirely on kernel core types and conventions already declared elsewhere in `vmlinux.h`: intrusive lists (`list_head`, `hlist_head`, `rb_node`), synchronization (`spinlock_t`, `raw_spinlock_t`, `mutex`, `completion`, `atomic_t`), device model (`device`, `device_driver`, `resource`), flexible arrays/zero-length arrays, bitfields, and endian-qualified scalar types.

Integration role: this header lets BPF-side C source compile against real kernel layouts without shipping kernel headers for every subsystem. The visible structs map directly onto live kernel memory, so tools can read fields from PCI devices, perf state, procfs internals, network sockets, scheduler state, SCSI devices, or security structures when BTF and verifier rules allow. Risks are mostly layout stability and misuse risks: these are kernel-version-specific private structs, many contain anonymous unions, callback pointers, bitfields, and flexible arrays, and several declarations show BTF/pahole artifacts such as `long: 64;` padding markers that are not semantic fields. Study notes: treat this file as a type dictionary, not business logic; focus on subsystem clusters relevant to the target BPF tool, and pay special attention to ops tables and “state root” structs (`pci_dev`, `perf_event`, `request_queue`, `scsi_device`, `sctp_association`, `rq`) because they anchor most cross-struct navigation in kernel memory.

### Chunk 11: `chunk-d674d3718b50-00011-of-00014`

## `sources/bcc/libbpf-tools/x86/vmlinux.h`

This chunk is a mid-file slice of a large kernel type-layout header for x86, consisting almost entirely of `struct`/`union` definitions. In this range it covers a wide span of subsystems: scatter-gather and shmem (`sg_*`, `shmem_*`), crypto algorithm vtables (`shash_alg`, `sig_alg`, `skcipher_alg`), signal/task state (`signal_struct`, `task_struct`, `thread_struct`), networking and sockets (`sk_*`, `sock_*`, `softnet_data`, `tcp_sock`, `tls_context`), RPC/SunRPC server transport (`svc_*`, `sock_xprt`, `xdr_stream`), ALSA (`snd_*` families), thermal management (`thermal_*`), device-mapper/traffic control (`target_type`, `tc_action_ops`, `tcf_*`), filesystems (`super_block`, `super_operations`), timers/timekeeping (`timekeeper`, `timerfd_ctx`, `tick_sched`), packet mmap ABI (`tpacket_*`), and tracing metadata (`trace_array`, `trace_event_*`, `trace_event_data_offsets_*`, `trace_event_raw_*`).

Important symbols are the subsystem anchor structs and callback tables: `task_struct`/`signal_struct`/`thread_struct` for scheduler and process inspection; `tcp_sock`, `sock`, `socket`, `sk_buff`, `skb_shared_info`, `tcp_skb_cb`, and `tls_*` for network/TLS state; `snd_pcm_*`, `snd_ctl_*`, `snd_seq_*`, `snd_timer_*` for ALSA control/data path and userspace ABI shims; `svc_rqst`, `svc_xprt`, `svc_serv`, `svc_program`, `svc_procedure` for RPC request processing; `tc_action_ops`, `tcf_proto_ops`, `target_type` for pluggable classifier/action and DM target operations; `super_block`/`super_operations` for VFS integration; `thermal_zone_device`/`thermal_cooling_device` for thermal policy; and the tracepoint families `trace_event_data_offsets_*` plus `trace_event_raw_*`, which encode per-event dynamic-string offsets and event payload layouts. User/kernel ABI-sensitive structs are also prominent: `stat`, `stat64`, `statx`, `sockaddr_nl`, `sockaddr_un`, `tcphdr`, `termios`, `tpacket_*`, `snd_*32` compat variants, and `snd_pcm_*32`.

Dependencies are extensive and explicit in field types: most structs depend on core kernel primitives (`list_head`, `hlist_head`, `rb_node`, `spinlock_t`, `mutex`, `rw_semaphore`, `wait_queue_head_t`, `work_struct`, `delayed_work`, `callback_head`, `refcount_t`, `atomic_t`), plus subsystem-local opaque types (`sk_buff`, `net_device`, `inode`, `file`, `page`, `crypto_*`, `napi_struct`, `ieee80211_*`, `rpc_*`, `dm_target`, `trace_event_call`). Integration-wise, this header serves as a compile-time mirror of kernel memory layout, letting libbpf/BPF-side code name and access concrete kernel fields and tracepoint payload structs without including in-tree kernel headers.

Main risks in this chunk are layout fragility and false ABI assumptions. Many structs are internal kernel implementation details, not stable interfaces: `task_struct`, `tcp_sock`, `softnet_data`, `trace_array`, `svc_rqst`, `thermal_zone_device`, and many driver-private structs can drift across kernel versions. There are numerous bitfields, anonymous unions/structs, flexible arrays (`char data[0]`, trailing `[0]` members), compat duplicates (`*32`, `stat64`, `snd_pcm_status32/64`), and explicit padding/cacheline separators, all of which are easy to misread in BPF programs if the running kernel does not match the generated header. Driver-private structs (`sky2_*`, `tg3_*`, `sony_sc`, `synaptics_*`) are especially brittle and only useful when a tool intentionally inspects that driver’s internals.

Study notes: treat this chunk as a type index, not executable logic. Start from the high-value inspection structs (`task_struct`, `tcp_sock`, `super_block`, `trace_event_call`, `snd_pcm_runtime`, `svc_rqst`) and then follow pointer fields into adjacent subsystem types. Separate stable UAPI-shaped structs from internal-only structs before drawing conclusions. For tracing work, the `trace_event_data_offsets_*` and `trace_event_raw_*` definitions are the key payload decoders in this slice; for networking work, `sock`/`sk_buff`/`tcp_sock`/`tls_context` form the main path; for userspace ABI study, focus on the `stat*`, `termios*`, `tpacket*`, and `snd_*32` pairs.

### Chunk 12: `chunk-d674d3718b50-00012-of-00014`

## `sources/bcc/libbpf-tools/x86/vmlinux.h`

This chunk is a dense kernel layout header slice. Its visible purpose is to expose concrete C type layouts for BPF- and tracing-adjacent code: a very large set of `struct trace_event_raw_*` payloads for tracepoints, followed by core tracing infrastructure types (`tracepoint`, `tracer`, `trace_probe_event`, `trace_uprobe`, `trace_kprobe`), and then many kernel subsystem structs (`transaction_s`, `tty_*`, `udp_*`, `uhci_*`, `usb_*`, `unix_sock`, `vc_data`, `virtio_*`, etc.). The file is not business logic; it is ABI/layout material that lets code compile against exact field offsets and enum-bearing record shapes.

Important visible symbol families:
- `struct trace_event_raw_*`: tracepoint record payloads across wireless (`cfg80211`, `drv_*`, `rdev_*`), block, ext4/jbd2, networking, sched, RPC/NFS, XDP, USB/xHCI, MM reclaim/compaction, power, IRQ, workqueue, and more.
- `__data_loc_*` fields inside many trace event structs: these are not direct pointers; they represent deferred/dynamic payload locations embedded in trace records and need special decoding.
- Tracing core types: `tracepoint`, `tracepoint_ext`, `tracer`, `tracer_flags`, `tracer_opt`, `trace_probe_event`, `trace_kprobe`, `trace_uprobe`, `traceprobe_parse_context`.
- Subsystem layout carriers: `transaction_s` for jbd2, `tty_struct`/`tty_driver`/`tty_operations`, `udp_sock`/`udp_table`, `usb_device`/`usb_interface`/`usb_hcd`/`urb`, `uhci_hcd`/`uhci_qh`/`uhci_td`, `unix_sock`, `vc_data`, `virtblk_req`, `virtio_admin_cmd_*`.

Dependencies and integration role:
- The trace event structs depend heavily on kernel scalar aliases and enums visible by use: `dev_t`, `ino_t`, `ktime_t`, `nl80211_*`, `sector_t`, `gfp_t`, `dma_addr_t`, `tid_t`, `enum zone_type`, `enum migrate_mode`, etc.
- Many fields are raw kernel pointers (`struct device *`, `struct sock *`, `void *`, `struct file *`), which indicates the header is meant for layout compatibility, not safe dereference by default.
- Packed or flexible-tail layouts appear repeatedly: `char __data[0];`, `...[0]`, and `__attribute__((packed))`. That matters for BPF readers, binary tooling, and any manual parsing of trace buffers or descriptor blobs.
- The file integrates multiple subsystems into one compilation surface, so a BPF tool can reference kernel types from tracing, networking, filesystem, USB, tty, MM, and scheduler code without local forward declarations.

Risks and pitfalls visible in this chunk:
- Layout fragility: many structs encode kernel internals directly; even small kernel changes can shift fields or add/remove members.
- Tracepoint parsing hazards: `__data_loc_*` fields require helper logic; treating them as plain values or pointers is wrong.
- Pointer fields are present for identity/correlation more than dereference safety. In BPF, verifier restrictions and CO-RE relocation rules matter.
- `char __data[0]`/flex-array tails mean record size is runtime-dependent.
- `__attribute__((packed))` and descriptor structs (`usb_*`, `trace_vif_entry`, `uc_fw_blob`) are sensitive to alignment assumptions.
- This chunk mixes stable external formats (USB descriptors, virtio headers) with unstable kernel-private internals (`tty_struct`, `transaction_s`, `uhci_hcd`), so not every visible type should be treated as equally portable.

Study notes:
- Treat the tracepoint structs as event schemas: group them by subsystem rather than reading linearly.
- Wireless tracing is especially dense here: `cfg80211_*`, `drv_*`, `rdev_*`, `wiphy_*`, `sta_*`, `station_*`, `link_*`.
- Storage/filesystem tracing is another major cluster: `ext4_*`, `jbd2_*`, block I/O, writeback, iomap.
- The lower section shifts from trace records to long-lived kernel object layouts; that is where BPF programs would need exact field names/offsets for runtime introspection.
- When researching a specific tool against this header, focus first on the exact structs it touches; this file is too broad to reason about safely as a whole.

### Chunk 13: `chunk-d674d3718b50-00013-of-00014`

## `sources/bcc/libbpf-tools/x86/vmlinux.h` (chunk `d674d3718b50-00013-of-00014`)

This chunk is a dense slice of a generated kernel type header: it contains no executable logic, but a large amount of ABI-relevant structure layout and function-signature metadata. The visible portion is dominated by kernel-facing data models for `virtio`, memory-management VMAs, `x86` platform/PMU state, `XDP`/AF_XDP, `XFRM`/IPsec, `xHCI`, `xtables`, decompression (`xz`), and a very large block of BTF helper / tracepoint typedefs (`btf_bpf_*`, `btf_trace_*`). Its practical purpose is to let BPF/libbpf-side code compile against exact kernel type layouts and callback signatures.

Important visible symbols are mostly layout anchors rather than behavior:
- `virtio_*` families: `virtio_blk`, `virtio_gpu_device`, `virtio_net_config`, `virtio_pci_device`, `virtio_scsi`, `virtqueue`, `vring_*`. These describe device config space, queue/ring formats, fencing, resource objects, and PCI transport plumbing.
- VM/MM types: `vm_area_struct`, `vm_fault`, `vm_operations_struct`, `vmap_*`, `vmclock_*`. These are key for tracing faults, mappings, and virtual memory internals.
- `x86_*`: `x86_pmu`, `x86_hybrid_pmu`, `x86_platform_ops`, `x86_init_ops`, `x86_pmu_config`. These expose perf/PMU capability and platform initialization state.
- Packet/data-path types: `xdp_frame`, `xdp_sock`, `xdp_umem`, `xsk_buff_pool`, `virtio_net_hdr*`.
- Security/network policy types: `xfrm_state`, `xfrm_policy`, `xfrm_selector`, `xt_match`, `xt_target`, `xt_table`.
- USB host controller types: `xhci_hcd`, `xhci_ring`, `xhci_command`, `xhci_virt_device`, `xhci_port`.
- Typedef blocks: `btf_bpf_*` define helper-style callable signatures; `btf_trace_*` define tracepoint callback prototypes across many subsystems.

Dependencies are pervasive and cross-subsystem. The structs embed many other kernel types not defined here in full, such as `drm_*`, `pci_dev`, `net_device`, `sk_buff`, `task_struct`, `work_struct`, `mutex`, `spinlock_t`, `list_head`, and `completion`. Endianness and ABI annotations matter throughout: `__le16/__le32/__le64`, `__virtio16/__virtio32/__virtio64`, `__attribute__((packed))`, bitfields, zero-length arrays (`[0]`), and flexible-like trailing buffers encode binary layouts that BPF CO-RE consumers must match exactly.

Integration role: this chunk supports kernel-introspection tooling rather than implementing drivers itself. For libbpf tools, these definitions are the substrate for CO-RE field reads, tracepoint argument typing, kprobe/fentry attachment, and safe decoding of kernel objects in networking, storage, GPU, USB, VM, and PMU paths. The huge `btf_trace_*` surface suggests this header is also used to type-check tracepoint handlers and other BTF-aware program entry points.

Risks and caveats:
- Layout drift is the main hazard: this header snapshot must match the target kernel’s BTF closely enough, especially for packed structs, bitfields, and queue/ring descriptors.
- Many visible members are transport or hardware ABI fields; misreading endianness (`__le*`, `__virtio*`) or array semantics (`[0]`) will corrupt interpretation.
- Function-pointer typedefs here are signatures only, not guarantees that a helper, tracepoint, or attachment point is available at runtime.
- This is only a partial chunk of a monolithic header, so some enums/macros/related structs needed for full interpretation are outside the prompt.

Study notes:
- Read this chunk by subsystem, not linearly: `virtio` -> `VM/MM` -> `x86 PMU` -> `XDP/XFRM` -> `xHCI` -> `btf_*`.
- Treat `virtqueue`/`vring_*`, `vm_area_struct`, `xdp_*`, `xfrm_state`, and `xhci_hcd` as anchor structs; many surrounding definitions exist to support those.
- For BPF research, the `btf_bpf_*` and `btf_trace_*` typedef blocks are high-value because they reveal callable helper signatures and tracepoint argument shapes without needing implementation bodies.

### Chunk 14: `chunk-d674d3718b50-00014-of-00014`

## `sources/bcc/libbpf-tools/x86/vmlinux.h`

This chunk is the tail of a generated kernel type/prototype header used by BPF/libbpf tooling on `x86`. It does not implement logic; it exposes kernel ABI surface so BPF programs can compile against kernel-visible types, tracepoint signatures, callback typedefs, and kfunc declarations.

**Purpose**
- Provides C declarations for BTF-derived tracepoint callback signatures such as `btf_trace_xdp_*`, `btf_trace_xhci_*`, `btf_trace_writeback_*`, and many others.
- Defines generic kernel callback typedefs (`ioctl_fn`, `task_work_func_t`, `rtc_irq_handler`, `udp_lookup_t`, etc.) so BPF-side code can reference exact kernel function pointer shapes.
- Exposes BPF kfunc prototypes behind `#ifndef BPF_NO_KFUNC_PROTOTYPES`, with `__weak __ksym` annotations, allowing BPF programs to call kernel-exported kfuncs when supported.
- Closes out `preserve_access_index` handling with `#ifndef BPF_NO_PRESERVE_ACCESS_INDEX` / `#pragma clang attribute pop`, indicating this file participates in CO-RE field-access compatibility.

**Important symbols/configuration**
- `btf_trace_*` typedefs: machine-generated trace event function signatures, grouped here mostly around `w`, `x`, and related subsystems (`xdp`, `xhci`, `xprt`, `writeback`, `workqueue`).
- Generic typedefs like `cb_t`, `read_block_fn`, `text_poke_f`, `splice_actor`, `xprt_switch_find_xprt_t`: these capture kernel callback ABI shapes for broad subsystem coverage.
- Forward declarations such as `struct net_bridge;`, `struct bpf_iter;`, `struct virtio_gpu_command;` reduce header dependencies while preserving type identity.
- Kfunc declarations include allocator/lifetime helpers (`bpf_obj_new_impl`, `bpf_obj_drop_impl`, `bpf_refcount_acquire_impl`), container helpers (`bpf_list_*`, `bpf_rbtree_*`), task/cgroup helpers (`bpf_task_*`, `bpf_cgroup_*`), dynptr APIs (`bpf_dynptr_*`), conntrack/XDP/SKB helpers (`bpf_skb_ct_*`, `bpf_xdp_ct_*`), workqueue support (`bpf_wq_*`), and a few test or subsystem-specific hooks (`bpf_fentry_test1`, `cubictcp_*`).

**Dependencies**
- Heavy dependence on kernel types visible only by name here: `struct sock`, `struct sk_buff`, `struct xdp_md`, `struct rpc_xprt`, `struct xhci_ring`, `struct cgroup`, `struct task_struct`, etc.
- Assumes BPF-related compiler attributes/macros exist: `__weak`, `__ksym`, `__bpf_fastcall`.
- Depends on Clang support for `#pragma clang attribute pop`, which is part of libbpf CO-RE header generation patterns.

**Integration role**
- Serves as the compile-time contract between `libbpf-tools` BPF code and the target kernel’s BTF-described ABI.
- Lets BPF programs use typed kernel references without including live kernel headers.
- The kfunc block is especially important for newer BPF features where helper access is expressed as symbol-like externs rather than classic helper IDs.

**Risks**
- This is ABI-sensitive generated content: symbol presence, signatures, and kfunc availability vary by kernel version and config.
- `__weak __ksym` means successful compilation does not guarantee runtime availability; unsupported kernels may reject program load or unresolved kfunc use.
- Architecture specificity matters: this file is under `x86/`, so using it outside the matching target/kernel model risks layout or symbol mismatches.
- Because the file is generated and massive, manual edits would be fragile and likely overwritten.

**Study notes**
- Treat this as reference data, not handwritten source.
- For BPF tool research, the most useful parts are:
  - tracepoint typedef names to identify attachable events,
  - kfunc prototypes to see what modern BPF capabilities the toolchain expects,
  - macro guards that show optional feature surfaces (`BPF_NO_KFUNC_PROTOTYPES`, `BPF_NO_PRESERVE_ACCESS_INDEX`).
- This chunk is specifically the file’s closing region: late-alphabet trace typedefs, miscellaneous callback typedefs, then the final kfunc prototype block and include/macro terminators.
