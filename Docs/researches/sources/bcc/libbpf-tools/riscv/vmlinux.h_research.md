# Research: sources/bcc/libbpf-tools/riscv/vmlinux.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bcc/libbpf-tools/riscv/vmlinux.h`
Chunk count: 10

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux.h/chunk-0879bd149ce6-00001-of-00010_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux.h/chunk-0879bd149ce6-00002-of-00010_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux.h/chunk-0879bd149ce6-00003-of-00010_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux.h/chunk-0879bd149ce6-00004-of-00010_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux.h/chunk-0879bd149ce6-00005-of-00010_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux.h/chunk-0879bd149ce6-00006-of-00010_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux.h/chunk-0879bd149ce6-00007-of-00010_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux.h/chunk-0879bd149ce6-00008-of-00010_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux.h/chunk-0879bd149ce6-00009-of-00010_research.md` |
| 10 | 2359296-2603959 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux.h/chunk-0879bd149ce6-00010-of-00010_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-0879bd149ce6-00001-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux.h`

This chunk is a partial view of a generated kernel type/constants header for RISC-V BPF/libbpf consumers. It contains almost no executable logic; its role is to snapshot kernel ABI-facing enums, typedefs, and compiler attributes so BPF programs can compile against a local kernel model without depending on full in-tree kernel headers at build time.

- **Purpose:** Provides a monolithic compatibility surface for BPF CO-RE style code. The opening macros are the key setup:
  - `__VMLINUX_H__` include guard.
  - `#pragma clang attribute push(... preserve_access_index ...)` enables CO-RE field relocation metadata unless `BPF_NO_PRESERVE_ACCESS_INDEX` is set.
  - `__ksym`, `__weak`, and `__bpf_fastcall` define attributes expected by BPF/libbpf code generation and symbol exposure.

- **Important symbols/configuration visible here:** The chunk is dominated by global `enum` constants and enum typedefs spanning many kernel subsystems:
  - BPF-specific ABI: `bpf_cmd`, `bpf_func_id`, `bpf_map_type`, `bpf_prog_type`, `bpf_attach_type`, `bpf_link_type`, `bpf_reg_type`, `bpf_return_type`, `BPF_*` flags and helper return codes.
  - Networking/user-kernel ABI: rtnetlink (`RTM_*`, `RTN_*`, `IFLA_*`, `IFA_*`, `NDA_*`), ethtool netlink families (`ETHTOOL_A_*`, `ETHTOOL_MSG_*`), socket/TCP/UDP/IP/XFRM enums, netdev netlink families (`NETDEV_*`).
  - Storage/block/device ABI: `AHCI_*`, `ATA_*`, `NVME_*`, `BLK_*`, `REQ_F_*`, integrity/checksum enums.
  - Filesystem/mm/cgroup/state constants: `EXT4_*`, `CGRP_*`, `FOLL_*`, `PAGE_*`, `CPUHP_*`, `cpuset_*`.
  - Compression/library enums embedded in kernel sources: many `ZSTD_*`, `HUF_*`, `FSE_*`, `inflate_mode`, etc.
  - The generator resolves name clashes by suffixing identifiers like `Opt_uid___2`, `VDDIO_RTC___2`, which is a strong sign this file is machine-generated.

- **Dependencies and assumptions:** This file depends on Clang understanding the attribute pragma and BPF-related attributes. Semantically it depends on the target kernel’s BTF/type layout and exported enum values matching what consumers expect. Even where CO-RE can relocate struct field access, raw enum values and helper IDs are compile-time constants and must match the running kernel/userspace API contract.

- **Integration role:** In a `libbpf-tools/riscv` tree, this header is the central kernel-model include for BPF C sources. Tools likely include it to get stable access to kernel constants, helper IDs, netlink values, and typed enums needed by verifier-safe programs and userspace-side decoding logic.

- **Risks / maintenance concerns:**
  - Kernel drift: a stale `vmlinux.h` can silently misdescribe enum values or omit newer helpers/features.
  - Namespace pollution: this header exports thousands of global enum constants, including generic names like `true`, `false`, `INDEX`, `FLAGS`, `TYPE`, `none`, increasing collision risk with local code/macros.
  - Build cost/readability: enormous generated headers slow preprocessing and are poor hand-edit targets.
  - Partial-chunk limitation: this chunk ends mid-declaration at `enum dax_driver_type { DAXDRV_`, so the file is incomplete here and any later structs/types are not visible.

- **Study notes:** Treat this as generated ABI data, not authored logic. For understanding actual tool behavior, focus first on the small attribute/macro preamble and the BPF-specific enums (`bpf_*`, `BPF_*`). Use the rest as a lookup table when a probe references a specific kernel constant or helper, and prefer regeneration over manual edits when kernel-version mismatches appear.

### Chunk 2: `chunk-0879bd149ce6-00002-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux.h`

This chunk is a mid-file slice of a very large kernel type header for RISC-V. It is dominated by autogenerated enum constants, typedef aliases, forward declarations, and selected struct layouts copied from kernel BTF/type info rather than hand-authored logic. The slice starts in the middle of enum declarations and ends in the middle of a struct, so it is not self-contained source.

Purpose and integration role: this header gives libbpf/BPF-side code exact kernel type names, enum values, integer widths, and layout metadata needed to compile probes against a particular kernel type universe. In this chunk, that includes broad subsystem coverage: DMA, netdev/ethtool, io_uring, IOMMU, NFS/RPC, PCI/USB/SCSI, power, tracing, scheduler/workqueue, XDP/XFRM, plus RISC-V-specific items like `perf_event_riscv_regs`, `kvm_riscv_hfence_type`, `kvm_riscv_sbi_ext_status`, `riscv_iommu_*`, and SBI extension enums such as `sbi_ext_id` and `sbi_ext_*_fid`.

Important symbols/configuration visible here:
- Kernel enum namespaces are preserved verbatim, e.g. `io_uring_op`, `netdev_cmd`, `skb_drop_reason`, `xdp_action`, `perf_event_type`, `power_supply_property`, `scsi_device_state`, `usb_device_state`.
- RISC-V architecture coverage is explicit via register numbering and SBI/IOMMU/KVM enums, which matters for arch-specific tracing and perf tooling.
- ABI-relevant base typedefs are established here: `u8/u16/u32/u64`, `s8/s16/s32/s64`, `size_t`, `pid_t`, `dma_addr_t`, `phys_addr_t`, `ktime_t`, `blk_opf_t`, `xdp_features_t`, etc.
- Many forward declarations (`struct folio`, `struct task_struct`, `struct rq`, `struct raw_spinlock`, `struct snd_pcm_substream`) allow later pointer-containing layouts without needing full definitions.
- Compression/internal kernel helper layouts are present, including `BIT_*`, `FSE_*`, `HUF_*`, `LZ4_streamDecode_t`, and many `ZSTD_*` structs. These are layout snapshots, not isolated libraries here.
- Several enums use special representation details such as `__attribute__((mode(byte)))`, and there are zero-length padding typedefs like `__pad_before_u32[0]`; both are layout-sensitive.

Dependencies visible in the chunk:
- Compiler builtins and GNU C extensions: `__int128`, zero-length arrays, bitfields, `__attribute__((mode(byte)))`.
- Cross-references to incomplete kernel structs and many previously-defined enums/types outside this slice; e.g. some structs refer to `ZSTD_longLengthType_e`, `symbolEncodingType_e`, `HUF_repeat`, `FSE_repeat`, `blockType_e`, `ZSTD_strategy`, which are not shown here and therefore prove this chunk is only part of a larger generated header.
- Numeric aliases depend on earlier kernel typedef chains (`__kernel_*`, `__u*`, `__s*`) that are continued here.

Risks:
- These values/layouts are kernel-snapshot specific. Enum numbers and struct fields can change across kernel versions, so BPF code compiled against the wrong `vmlinux.h` can silently misinterpret state.
- Many items here are kernel-internal implementation details, not stable userspace ABI. Treating them as stable contracts would be unsafe.
- The chunk is partial: it starts/ends mid-definition, so any standalone reasoning about completeness, includeability, or direct compilation would be wrong.
- Duplicate or aliased enum values are common (`PG_*`, `NF_*`, `MEMBARRIER_*`, etc.); study consumers carefully to understand whether names are semantic aliases or distinct states with shared encoding.

Study notes:
- Read this file as a type/constant database, not business logic.
- For tracing work, focus on the enum families matching your target subsystem rather than the whole header.
- For CO-RE/BTF analysis, prioritize exact numeric enums and concrete struct field order over comments or naming style.
- RISC-V-specific work should start with `perf_event_riscv_regs`, `sbi_ext_*`, `kvm_riscv_*`, and `riscv_iommu_*`; generic networking/storage work should use the matching `netdev_*`, `skb_drop_reason`, `xdp_*`, `scsi_*`, `nfs_*`, and `rpc_*` families here.

### Chunk 3: `chunk-0879bd149ce6-00003-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux.h`

**Purpose**  
This chunk is a large slice of kernel type/layout declarations for the RISC-V `vmlinux.h` used by libbpf-style tooling. It is mostly ABI/layout data: structs, unions, bitfields, packed firmware tables, kernel object models, and BPF-visible contexts. There is essentially no executable logic here; the value is in exact field layout.

**Important symbols and configuration visible here**  
The chunk spans several major type families:

- **Firmware / platform ABI**
  - `dvd_authinfo`, `dvd_struct`, `dvd_layer`, `rpc_state`
  - Extensive **EFI** types: `efi_guid_t`, `efi_runtime_services_t`, `efi_system_table_t`, `efi_loaded_image_t`, `efi_memory_desc_t`
  - Extensive **ACPI** types: `acpi_device`, `acpi_resource`, `acpi_table_*`, `acpi_walk_state`, `acpi_namespace_node`, `acpi_object_*`, `aml_resource_*`
  - Many of these use `__attribute__((packed))`, explicit-width integers, bitfields, and trailing flexible/zero-length arrays.

- **Kernel core object model / synchronization**
  - `device`, `kobject`, `mutex`, `spinlock_t`, `seqlock_t`, `completion`, `wait_queue_head_t`, `work_struct`, `timer_list`
  - Filesystem / MM bases: `file`, `inode`, `address_space`, `backing_dev_info`
  - Networking / queuing bases: `sock`, `sk_buff`, `Qdisc`, `Qdisc_ops`

- **Storage / driver subsystems**
  - SCSI / ATA / AHCI: `Scsi_Host`, `ata_host`, `ata_port`, `ata_link`, `ata_device`, `ata_port_operations`, `ahci_host_priv`, `ahci_port_priv`
  - Block layer: `bio`, `bio_vec`, `bio_set`, `blk_mq_*`, `block_device`, `block_device_operations`, `bfq_*`

- **Compression / crypto internals**
  - Zstd state types: `ZSTD_CCtx`, `ZSTD_DCtx`, `ldmState_t`, `seqState_t`
  - Crypto algorithm registration/request types: `crypto_alg`, `aead_alg`, `ahash_alg`, `akcipher_alg`, `acomp_alg`, request structs

- **RISC-V architecture state**
  - `__riscv_*_ext_state`, `__riscv_v_ext_state`, `user_regs_struct`, `pt_regs`
  - These are especially relevant for probe/perf-event BPF programs on RISC-V.

- **BPF-facing ABI and verifier/runtime internals**
  - Program contexts: `__sk_buff`, `xdp_md`, `bpf_sock`, `bpf_sock_addr`, `bpf_sock_ops`, `sk_msg_md`, `bpf_perf_event_data`, `bpf_raw_tracepoint_args`, `bpf_sysctl`, `bpf_sockopt`, `sk_reuseport_md`, `bpf_sk_lookup`
  - Kernel-side paired contexts: `*_kern` forms and the mapping table `bpf_ctx_convert`
  - Userspace syscall ABI: giant `union bpf_attr`
  - Map/program metadata: `bpf_map`, `bpf_array`, `bpf_htab`, `bpf_dtab`, `bpf_prog_array`, `bpf_link`, `bpf_iter_*`
  - Verifier state: `bpf_reg_state`, `bpf_func_state`, `bpf_insn_aux_data`, `bpf_call_arg_meta`, `bpf_func_proto`

**Dependencies and relationships visible in this chunk**  
- The file relies heavily on **forward declarations** (`struct sock`, `struct device`, `struct acpi_namespace_node`, etc.) and previously-defined primitive/kernel typedefs from earlier parts of `vmlinux.h`.
- Many declarations are tightly coupled:
  - `Qdisc` <-> `Qdisc_ops` / `Qdisc_class_ops`
  - `device` <-> `kobject` / `dev_pm_info` / `device_driver`
  - `ata_port` <-> `ata_link` / `ata_device` / `ata_port_operations`
  - `sock` <-> `sk_buff` / `socket_lock_t`
  - `bpf_*` user contexts <-> kernel contexts through `bpf_ctx_convert`
  - `bpf_map` is embedded by concrete map types (`bpf_array`, `bpf_htab`, `bpf_dtab`, `bpf_arena`, `bpf_cgroup_storage_map`)

**Integration role**  
For libbpf tools, this chunk primarily provides **field offsets and type shapes** needed for CO-RE relocation and for compiling BPF programs against kernel structs on RISC-V. The most practically important visible areas are:

- `pt_regs` / `user_regs_struct` for kprobes, uprobes, perf events
- `__sk_buff`, `xdp_md`, `bpf_sock*`, `sk_msg_md`, `bpf_flow_keys` for networking programs
- `union bpf_attr` and `bpf_map` family for tooling that reasons about BPF syscalls/maps
- `device`, `sock`, `sk_buff`, `bio`, `ata_*`, `acpi_*` when tracing kernel internals

**Risks / gotchas**
- This is a **partial chunk** of a much larger generated header, so some types/functions are incomplete here.
- Heavy use of **bitfields**, **packed structs**, **mixed 32/64-bit EFI unions**, and **zero-length/flexible arrays** means layout sensitivity is high.
- Many declarations are **internal kernel structs**, not stable UAPI. Field presence/order can vary across kernel versions.
- For BPF consumers, using deep internal structs like `sock`, `sk_buff`, `device`, `ata_*`, or verifier internals is higher-risk than using canonical BPF context structs.
- The visible `union bpf_attr` is especially ABI-sensitive: command-specific layouts share the same union storage.

**Study notes**
- Treat this chunk as a **layout catalog**, not logic.
- Best entry points for understanding practical use:
  - `pt_regs` and `user_regs_struct`
  - `__sk_buff`, `xdp_md`, `bpf_sock`, `bpf_flow_keys`
  - `union bpf_attr`
  - `bpf_map` plus concrete map structs (`bpf_array`, `bpf_htab`, `bpf_dtab`)
  - `bpf_reg_state` / `bpf_func_state` if studying verifier internals
- The ACPI/EFI portions are useful if tracing firmware/resource parsing, but they are mostly table-schema definitions rather than active control flow.

### Chunk 4: `chunk-0879bd149ce6-00004-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux.h`

**Purpose.** This chunk is a generated kernel type snapshot, not hand-written program logic. It exposes a large RISC-V kernel BTF surface to BPF/libbpf tooling by materializing kernel structs, unions, typedefs, and callback signatures in C form. In this slice, the center of gravity is BPF internals, then a wide spillover of kernel subsystem ABI types that BPF programs or helpers may reference.

**Important symbols/configuration.** The densest block is BPF metadata and runtime state: `bpf_link_info`, `bpf_link_ops`, `bpf_map_info`, `bpf_map_ops`, `bpf_prog`, `bpf_prog_aux`, `bpf_prog_info`, `bpf_verifier_env`, `bpf_verifier_ops`, `bpf_verifier_state`, `bpf_subprog_info`, `bpf_ringbuf`, `bpf_local_storage*`, `bpf_struct_ops*`, `bpf_trampoline`, `bpf_tracing_link`, `bpf_uprobe*`, `bpf_token`, and `btf*` families. These definitions encode kernel-facing contracts: attach modes, verifier bookkeeping, JIT/offload state, BTF records, local storage layouts, trampolines, and ring-buffer memory layout. The visible `btf` block is especially important because it defines the type metadata model (`btf_header`, `btf_type`, `btf_member`, `btf_record`, `btf_show`, `btf_verifier_env`) that makes CO-RE-style relocation and typed helper integration possible.

**Dependencies.** Almost every major type depends on other kernel primitives already declared elsewhere in the header: `struct file`, `struct module`, `struct net_device`, `struct task_struct`, `struct page`, `struct mutex`, `spinlock_t`, `raw_spinlock_t`, `refcount_t`, `atomic_t`, `list_head`, `hlist_head`, `rb_node`, `seq_file`, and many enum types. This is expected for `vmlinux.h`: it is a transitive type graph, not an isolated module API. The BPF structs also depend heavily on BTF types and verifier state types, showing tight coupling between program loading, validation, attach/link management, and runtime execution.

**Integration role.** In a libbpf-tools repository, this file is the compile-time bridge between BPF C sources and the running kernel’s type universe. The visible content suggests three practical roles: enabling field/offset-safe access to kernel objects from BPF code, exposing attach/link/map/prog ABI structs for loader-side interaction, and preserving enough subsystem type detail for probes touching networking, cgroups, DMA, PCIe, clocks, storage, EFI, or drivers like `e1000`. The enormous subsystem breadth is a sign that the header mirrors kernel BTF wholesale rather than curating only project-local types.

**Risks.** The main risk is ABI drift: these layouts, flags, bitfields, and callback signatures are kernel-version- and architecture-sensitive. Large structs like `bpf_prog_aux`, `bpf_verifier_env`, `bpf_ringbuf`, `cgroup`, `dw_pcie`, `dw_i2c_dev`, `e1000_adapter`, and EFI protocol unions are especially fragile. Bitfields and packed/on-wire structs such as `btf_header`, `cfi_ident`, `drm_dsc_picture_parameter_set`, compat syscall structs, and EFI mixed-mode protocol unions are easy to misuse if code assumes stable layout across kernels. Because this is generated data, manual edits would be high risk and likely overwritten.

**Study notes.** Read this as an ABI dictionary, not as executable logic. For BPF-focused research, start with `bpf_prog`/`bpf_prog_aux`, `bpf_map_ops`, `bpf_link_info`, `bpf_verifier_env`, `bpf_struct_ops_desc`, and the `btf*` families; those are the most semantically rich definitions in this chunk. The later subsystem blocks are useful mainly when a BPF program dereferences those kernel objects or when loader code needs exact struct layout compatibility.

### Chunk 5: `chunk-0879bd149ce6-00005-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux.h`

This chunk is a large mid-file slice of `vmlinux.h` that mirrors kernel type layouts rather than implementing behavior. In practice, its purpose is to provide compile-time C definitions for kernel structs, enums, bitfields, flexible-array shapes, and callback signatures so BPF/libbpf code can name kernel objects and read fields with correct RISC-V layout assumptions.

Important visible symbol clusters:
- Firmware / platform / bus types: `efi_*`, `ehci_*`, `hc_driver`, `platform_device`, `fwnode_*`, `generic_pm_domain`, `regulator_*`, `gpio_*`, `i2c_*`, `hid_*`, `fb_*`, `hwmon_*`, `iio_*`.
- Filesystem and VFS-heavy layouts: `export_operations`, `file_operations`, `inode_operations`, `fs_context`, `fs_parameter_spec`, many `ext4_*` structs, FAT structs, `fiemap*`, `fsmap*`, `fsnotify_*`.
- Networking ABI/state: `ethtool_*`, `ethnl_*`, `flow_*`, `fib*`, `inet*`, `icmp*`, `igmp*`, `ipv6_*`, `genl_*`, `gss_*`.
- Async/I/O internals: `epoll*`, `event*`, and a large `io_uring` block (`io_ring_ctx`, `io_kiocb`, `io_uring_sqe`, `io_rings`, resource tables, timeout/poll/buffer structs).
- ELF / core-dump layouts: `Elf32_*`, `Elf64_*`, `elf_prstatus`, `elf_note_info`, `memelfnote`.

Dependencies are pervasive and structural. Most definitions rely on earlier kernel typedefs and primitives such as `u32`, `__le32`, `__be32`, `list_head`, `hlist_node`, `rb_node`, `xarray`, `spinlock_t`, `mutex`, `atomic_t`, `refcount_t`, `work_struct`, `timer_list`, `delayed_work`, `callback_head`, `wait_queue_head_t`, and forward-declared subsystem structs (`net_device`, `task_struct`, `super_block`, `inode`, `file`, `usb_hcd`, `bio`, `sock`, etc.). The header’s integration role is therefore as an ABI/type bridge: BPF-side code includes these definitions to access kernel memory with the same field order, padding, bitfield packing, and flexible-array conventions the running kernel uses.

High-value study areas in this slice:
- `ethtool_ops`, `ethnl_request_ops`, and `flow_*` show how NIC feature control, RSS, flow classification, and offload metadata are represented.
- `ext4_sb_info`, `ext4_inode_info`, and related `ext4_fc_*`/extent structs expose ext4 runtime state, allocation, fast-commit, and extent-tree formats.
- `io_ring_ctx`, `io_kiocb`, `io_uring_sqe`, and ring offset structs capture the core io_uring in-kernel model: SQ/CQ layout, registered resources, async work, timeouts, poll, and task-work completion.
- `fib*` / `inet*` / `ipv6_*` groups reveal routing table, nexthop, bind bucket, socket, and protocol handler layouts that are common BPF tracing targets.

Risks and caveats:
- This is layout-sensitive kernel ABI data, not a stable API. Any kernel version or config drift can reorder fields, change bitfields, or resize flexible-array tails.
- Many structs use zero-length/flexible arrays (`[0]`) and packed/bitfield forms (`__attribute__((packed))`, sub-byte flags). BPF code must not assume normal C object sizing beyond the fixed prefix.
- Several structs embed function pointers and callback tables (`*_ops`, protocol handlers). These are useful for identification but unsafe to treat as callable interfaces from BPF.
- Duplicate or near-duplicate kernel/user/compat forms appear (`elf_note_info` vs `elf_note_info___2`, `fb_fix_screeninfo` vs `fb_fix_screeninfo32`, `ff_effect` vs compat variant). Tooling must match the exact struct used by the traced path.
- Because this is only chunk 5/10, no conclusions should be made about header prologue, macros, enums, or related helper typedefs not visible here.

Study notes:
- Read this file as a schema dump. The main value is field names, nesting, and layout boundaries.
- When researching a subsystem, start from its top-level state carrier in this chunk: `io_ring_ctx`, `ext4_sb_info`, `fib6_info`, `ethtool_ops`, `hid_device`, `iio_dev`, `generic_pm_domain`.
- Pay attention to embedded lists/RCU/work/timer fields; they indicate object lifetime and concurrency patterns even without function bodies.
- For BPF use, prefer stable observational fields over internal counters/flags unless the target kernel version is tightly controlled.

### Chunk 6: `chunk-0879bd149ce6-00006-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux.h`

Purpose: this is a generated RISC-V `vmlinux.h` slice exposing kernel type layouts to libbpf/BPF tooling. The chunk is purely data-model surface: structs, typedefs, enums-in-fields, flexible arrays, and callback signatures that let CO-RE BPF programs read kernel memory with the right offsets. This chunk starts mid-`io_uring_params` and ends mid-`netlink_sock`, so it is only a partial ABI view.

Important symbol clusters:
- `io_uring_*`, `io_wq*`, `io_wait*`, `kioctx*`: async I/O and worker-queue internals, with rings, resource registration, wait queues, cancellation, and legacy AIO context state.
- `iomap*`, `iommu*`, `iopf*`: storage mapping and DMA/IOMMU abstractions, heavy on function-pointer ops tables and driver callbacks.
- Networking data models dominate the chunk: IPv4/IPv6 headers and socket state (`ipv6_pinfo`, `ip_tunnel*`, `neigh*`, `netns_*`, `net`, `net_device`, `net_device_ops`, bridge/FDB/VLAN structs, netlink structs). These are the most likely probe targets in BPF networking tools.
- IRQ/device/kernel core types: `irq_chip`, `irq_desc`, `irq_domain*`, `module`, `kernel_param`, `kernfs*`, `key*`, `kthread*`, `mm_struct`, `mmu_notifier*`.
- Filesystem/block/storage types: ISO9660 (`iso_*`, `isofs_*`), JBD2 journaling (`journal_s`, `journal_superblock_s`, revoke/tag structs), loop, MMC/SD, MTD, netfs.
- RISC-V virtualization is explicit: `kvm_run`, `kvm_vcpu*`, `kvm_arch`, `kvm_cpu_context`, `kvm_pmu`, `kvm_aia`, which matter for arch-specific tracing.

Dependencies and integration role:
- Most structs are deeply cross-linked by pointers to other kernel objects (`task_struct`, `file`, `inode`, `sock`, `net_device`, `mm_struct`, `device`), showing that this header is a shared type universe rather than a module-local API.
- Function-pointer tables (`*_ops`, `net_device_ops`, `iommu_ops`, `mmc_host_ops`, `kernfs_ops`, `netfs_request_ops`) encode subsystem extension points; BPF tools usually use them only as layout anchors, not to call them.
- Many types are wire/ABI facing: protocol headers (`ipv6hdr`, `ip_auth_hdr`, `mpls_shim_hdr`), ioctl/user ABI structs (`kvm_run`, `mtd_*_req`, `mmc_ioc_cmd`, `msqid_ds`, `loop_info64`), and packed/on-disk formats (`lzma_header`, ISO/JBD2 structs). Layout fidelity matters more than behavior here.
- The file’s role in `libbpf-tools` is to let BPF programs compile against kernel types without including full kernel headers, especially for CO-RE relocations on RISC-V.

Risks:
- High ABI fragility: bitfields, anonymous unions, flexible arrays (`[0]`), and packed structs are common; these are exactly the areas where kernel-version drift can break assumptions.
- This is architecture-specific generated output; layouts such as `kvm_cpu_context`, pointer sizes, cacheline padding, and anonymous alignment fields are RISC-V specific and should not be reused for other targets.
- Some structs are incomplete in this chunk (`io_uring_params` starts truncated, `netlink_sock` ends truncated), so field lists here are not safe as complete references.
- Presence of internal kernel-only types (`journal_s`, `mm_struct`, `net_device`) means consumers must treat them as observational layouts, not stable APIs.

Study notes:
- Read this file as a kernel memory schema, not handwritten logic.
- For tracing-oriented study, the highest-yield regions in this chunk are `io_uring_*`, `kvm_*`, `mm_struct`/MMU notifier types, and the `net`/`net_device`/`neigh`/bridge families.
- For ABI-sensitive work, pay special attention to flexible-array tails, endian-marked fields (`__be*`, `__le*`), and ops tables; those usually signal user/kernel or subsystem boundaries.

### Chunk 7: `chunk-0879bd149ce6-00007-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux.h`

**Purpose**  
This chunk is part of an auto-generated `vmlinux.h` BTF header for RISC-V libbpf tools. It is not executable logic; it is a kernel type/layout catalog that lets BPF programs compile against concrete kernel structs, enums, bitfields, and callback signatures without depending on in-tree kernel headers.

**Important symbols and configuration surface**  
The visible slice is dominated by subsystem data-model definitions rather than macros or functions.

Key type families in this chunk:
- **Netlink / routing / netfilter**: `netlink_table`, `netlink_tap`, `nexthop`, `nh_group`, `nh_info`, `nf_conn`, `nf_hook_state`, `nf_logger`, `nf_queue_entry`, `nla_policy`, `nlmsghdr`, `nlmsgerr`.
- **NFS / RPC / pNFS / lock manager**: very large coverage of `nfs_*`, `nfs4_*`, `pnfs_*`, `rpc_*`, `nlm_*`, including client/session/state/layout/commit/pathconf/fsinfo/open/lock/readdir/writeback structures.
- **Storage / platform infra**: `nvdimm*`, `nvmem*`, `regmap*`, `regulator*`, `request_queue`, `request`, `queue_limits`.
- **PCI / PHY / phylink / PMU / perf**: `pci_dev`, `pci_bus`, `pci_driver`, `phy_device`, `phy_driver`, `phylink`, `pmu`, `perf_event`, `perf_event_attr`, `perf_buffer`.
- **Core kernel / memory / RCU / proc**: `page_pool`, `pipe_inode_info`, `pid`, `pid_namespace`, `proc_dir_entry`, `proto`, `proto_ops`, `rcu_data`, `rcu_state`, `ring_buffer_per_cpu`.
- **RISC-V-specific ABI surface**: `plic_priv`, `rintc_data`, `riscv_cpuinfo`, `riscv_hwprobe`, `riscv_iommu_*`, `riscv_pmu`, `riscv_efi_boot_protocol`.

Notable structural traits:
- Heavy use of **forward declarations** (`struct nfs_server;`, `struct pnfs_layout_segment;`, etc.) to preserve type connectivity without full definitions everywhere.
- Many **callback-bearing structs** (`*_ops`, `proto`, `pmu`, `phy_ops`, `regulator_ops`, `rpc_authops`), which matter for tracing because they expose kernel control-flow attachment points.
- Many **bitfields / flexible arrays / zero-length arrays**, e.g. `nh_entries[0]`, `array[0]`, `bits[2]`, packed structs like `netsfhdr`, `ntb_info_regs`, `ptp_header`.

**Dependencies**  
This chunk depends on the kernel’s fundamental ABI vocabulary being present in the generated header:
- intrusive containers and sync primitives: `list_head`, `hlist_*`, `rb_node`, `rhashtable`, `xarray`, `spinlock_t`, `mutex`, `wait_queue_head_t`, `completion`, `callback_head`
- network/storage core structs: `sock`, `socket`, `sk_buff`, `net`, `net_device`, `inode`, `file`, `super_block`, `page`, `folio`, `bio`
- scalar kernel typedefs and endianness types: `u32`, `__be16`, `ktime_t`, `refcount_t`, `atomic_t`, etc.

Because this is generated type state, the real dependency is **kernel BTF layout compatibility** for the target RISC-V kernel build.

**Integration role**  
Within `bcc/libbpf-tools`, this header is the compile-time bridge between BPF source and kernel memory layout. Tools can safely declare/read fields from live kernel objects using CO-RE relocations instead of hardcoding offsets. This chunk specifically enables observation across networking, routing, NFS/RPC, storage, PCI, perf, and RISC-V interrupt/IOMMU internals.

**Risks**  
- **Kernel-version drift**: these structs are extremely version-sensitive; field presence/order/bitfields can change across kernels.
- **Architecture specificity**: this file is in `riscv/`; reusing it on non-RISC-V targets is unsafe.
- **Flexible-array and packed-layout hazards**: BPF readers must avoid naive size assumptions for `[0]` tails and packed structs.
- **Subsystem breadth**: the file exposes far more than any single tool needs, so accidental coupling to unstable fields is easy.
- **Trace fragility**: many fields here are pointers to deep object graphs; nullability and lifetime rules are not encoded in the header.

**Study notes**  
- Treat this file as **ABI data**, not hand-maintained source.
- For research, cluster by subsystem rather than scanning top-to-bottom; this chunk naturally groups into netlink/netfilter, NFS/RPC, device/power/regmap, PCI/PHY, and core kernel infra.
- For BPF work, prioritize structs that appear in probe arguments or stable trace contexts; avoid deep traversal into optional substructures unless the target program clearly needs them.
- When reviewing field accesses in libbpf tools, verify they correspond to definitions present here; that is the practical contract this header provides.

### Chunk 8: `chunk-0879bd149ce6-00008-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux.h`

This chunk is part of an auto-generated `vmlinux.h` for RISC-V: a flattened mirror of Linux kernel BTF type information consumed by `libbpf-tools`. It is not hand-written subsystem logic; its purpose is to give BPF programs and related user-space tooling concrete C layouts for kernel structs, enums, bitfields, callback tables, and UAPI-visible records.

Important visible symbol families:
- SUNRPC/RPC transport and client types: `rpc_clnt`, `rpc_xprt`, `rpc_rqst`, `rpc_task_setup`, `rpc_xprt_ops`, `rpc_program`, `rpc_procinfo`, `svc_rqst`, `svc_serv`, `svc_xprt`, `sock_xprt`, `sunrpc_net`. These define client/server RPC object graphs, transport ops tables, request buffers (`xdr_buf`, `xdr_stream`), and per-net state.
- Messaging / IPC / device frameworks: `rpmsg_*`, `rpmb_*`, `rtc_*`, `sdhci_*`, `sdio_*`, `spi_*`, `spi_mem_*`, `spi_nor_*`, `serio*`, `swnode`, `syscon*`, `watchdog_device`. Most are driver-core-facing layout contracts with heavy use of ops tables.
- Scheduler / tasking / signal state: `rq`, `sched_*`, `task_struct`, `thread_struct`, `signal_struct`, `sighand_struct`, `rseq`, `rt_*`, `wake_q_*`. These are core kernel ABI-relevant layouts that tracing tools often read for scheduling, run queue, and task lifetime analysis.
- Storage and filesystem types: `scsi_*`, `super_block`, `super_operations`, `shmem_*`, `shmid_*`, `swap_*`, `shrinker*`.
- Security / policy / syscall mediation: `seccomp*`, `security_hook_list`, `security_list_options`, `selinux_*`, `sidtab*`, `task_security_struct`, `superblock_security_struct`.
- Networking protocol state: `sock*`, `socket`, `softnet_data`, `skb_*`, `sec_path`, `sctp_*`, `tcp_sock`, `tcp_info`, `tcp_congestion_ops`, `tc_*` traffic-control types, plus many UAPI headers like `sockaddr_nl`, `sockaddr_un`, `tcphdr`.

Dependencies and integration role:
- These declarations depend on many kernel primitive types defined elsewhere in `vmlinux.h`: `list_head`, `spinlock_t`, `atomic_t`, `kref`, `work_struct`, `timer_list`, `sk_buff`, `device`, `inode`, `sock`, `net`, `cred`, `page`, endianness aliases like `__be32`, and RISC-V arch state types such as `user_regs_struct` and `__riscv_*_ext_state`.
- Function-pointer members (`*_ops`, `*_driver`, `*_class_ops`) model kernel callback interfaces. In BPF they are mainly useful for field-offset awareness, not invocation.
- Zero-length/flexible arrays and packed/UAPI records (`char data[0]`, `frags[17]`, `__attribute__((packed))`) indicate binary layout sensitivity for tracing, perf decoding, and ioctl/netlink/syscall structure interpretation.

Risks:
- This file is kernel-version- and architecture-specific. Any tool that hardcodes these layouts without CO-RE/BTF relocation can break when fields move, bitfields change, or optional config alters struct shape.
- Large internal structs such as `task_struct`, `tcp_sock`, `sctp_association`, `rpc_xprt`, and `scsi_device` are especially unstable across kernel releases.
- Bitfields, anonymous unions, and packed structs create high offset/alignment risk if copied into non-BTF-aware code.
- Some types here are UAPI-ish while others are internal-only; mixing them can cause false assumptions about stability.

Study notes:
- Treat this file as a generated kernel type database, not as authoritative subsystem documentation.
- For learning, group fields by role: ownership/lifetime (`refcount_t`, `kref`), linkage (`list_head`, `rb_node`, `hlist_node`), callbacks (`*_ops`), buffers (`xdr_buf`, `sk_buff`, DMA buffers), and per-CPU/per-net/per-device anchoring.
- For BPF work, prefer reading only the specific fields you need and rely on BTF/CO-RE rather than assuming the full struct is stable.
- This chunk is especially valuable if the work item touches RISC-V signal context, scheduler/task tracing, SUNRPC, SCTP/TCP socket internals, SPI NOR, or ALSA SoC, because it exposes the exact field names and nesting used by the target kernel build.

### Chunk 9: `chunk-0879bd149ce6-00009-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux.h`

Purpose: this chunk is part of a generated `vmlinux.h` for RISC-V, exposing kernel type layouts to libbpf/eBPF programs. It is data-only: mostly `struct`/`union`/typedef declarations, no executable logic. The visible slice is broad and kernel-ABI oriented, covering thermal, timekeeping, throttling, TLS/networking, tracing/ftrace payloads, TTY/UART, USB, and assorted subsystem internals.

Important symbols and configuration:
- Core thermal/time/block control types: `thermal_zone_device`, `thermal_cooling_device`, `thermal_trip*`, `throtl_data`, `throtl_grp`, `timekeeper`, `timer_list`, `tick_sched`, `time_namespace`.
- TLS and socket-adjacent kernel structs: `tls_context`, `tls_sw_context_{rx,tx}`, `tls_crypto_info*`, `udp_sock`, `udp6_sock`, `unix_sock`.
- Ftrace/tracepoint plumbing: `trace_array`, `trace_buffer`, `trace_event_call`, `trace_event_class`, `trace_event_file`, `trace_probe`, `tracepoint`, `tracer`, plus a very large set of `trace_event_data_offsets_*` and `trace_event_raw_*` payload structs.
- Device/driver ABI-heavy types: `tty_*`, `uart_*`, `urb`, `usb_device`, `usb_interface`, `usb_host_endpoint`, `usb_gadget`, `usb_hcd`, many USB descriptor structs marked `__attribute__((packed))`.
- Layout patterns worth noting for BPF consumers: flexible or zero-length tails (`foo[0]`), packed protocol descriptors, bitfields, embedded function pointers, and many forward references to other kernel structs/enums.

Dependencies:
- This chunk depends on scalar typedefs, enums, and forward declarations defined elsewhere in the same generated header, such as `struct task_struct`, `struct sock`, `enum thermal_trip_type`, `struct trace_entry`, `ktime_t`, `dev_t`, `gfp_t`, `pm_message_t`, and many subsystem-specific enums.
- The `trace_event_raw_*` types depend on the tracing core’s convention that `__data_loc_*` fields index variable-length payload data appended after the fixed struct body.
- USB/TTY/UART parts mirror Linux internal driver ABI, not stable userspace headers.

Integration role:
- In libbpf-tools, this header is the compile-time schema that lets eBPF programs read kernel objects and tracepoint payloads with CO-RE relocations.
- The especially dense `trace_event_raw_*` area is likely used by tracepoint-based BPF tools to decode event context without handwritten per-event structs.
- The USB/TTY/UART/network structs enable direct field access when probes attach to those subsystems’ kprobes, tracepoints, or BTF-enabled hooks.

Risks:
- High ABI drift risk: these layouts are kernel-version and arch specific; regenerated headers must match the target kernel/BTF.
- Many structs include function pointers and internal locks; BPF programs can usually inspect presence or surrounding state, but not meaningfully invoke or rely on unstable internals.
- Zero-length/flexible-array members and packed USB descriptors are easy places to misread size/alignment if a tool assumes normal C layout.
- The huge tracepoint surface means semantic mismatches are easy: `trace_event_data_offsets_*` only describe dynamic field offsets, while `trace_event_raw_*` hold the fixed payload prefix.
- Because this is only a partial chunk, relationships outside the visible slice should not be assumed.

Study notes:
- Treat this file as generated kernel-schema, not hand-maintained logic.
- For tracing work, focus first on `trace_event_call` / `trace_event_class` / `tracepoint`, then the relevant `trace_event_raw_*` payload struct for an event family.
- For device/protocol work, prioritize the packed USB descriptor structs and transport state structs (`urb`, `usb_device`, `tty_struct`, `uart_8250_port`) because those are most layout-sensitive.
- For BPF portability, prefer field-by-field CO-RE access rather than assuming full struct size or contiguous tail data layout.

### Chunk 10: `chunk-0879bd149ce6-00010-of-00010`

## sources/bcc/libbpf-tools/riscv/vmlinux.h

This chunk is the tail of a generated `vmlinux.h` for RISC-V: a BTF-derived kernel type catalog used by libbpf-style BPF programs for CO-RE field access and kfunc declarations. It is not hand-written logic; its value is in exact type layouts, enum/function-pointer signatures, packed structs, and symbol prototypes that let BPF code compile against kernel internals.

Important visible symbol groups:
- Userspace/kernel ABI structs: `usbdevfs_*`, `virtio_*_config`, `virtio_net_hdr*`, `virtio_scsi_*`, `watchdog_*`, `xattr_*`, `xfrm_*`, `xhci_*`, `z_stream_s`.
- Core kernel object layouts relevant to tracing: `user_namespace`, `vm_area_struct`, `vm_fault`, `virtio_device`, `virtqueue`, `vring_*`, `workqueue_struct`, `worker_pool`, `xdp_*`, `xsk_buff_pool`, `xfrm_state`, `xhci_hcd`.
- Massive callback typedef surface: `btf_bpf_*` helpers, `btf_trace_*` tracepoint callback signatures, subsystem callback types (`pm_callback_t`, `task_work_func_t`, `writepage_t`, etc.).
- BPF kfunc declarations at the end, gated by `#ifndef BPF_NO_KFUNC_PROTOTYPES`, with `__weak __ksym` and some `__bpf_fastcall` annotations. `#ifndef BPF_NO_PRESERVE_ACCESS_INDEX` / `#pragma clang attribute pop` shows this file participates in CO-RE preserve-access-index handling.

Dependencies and integration role:
- Depends on many kernel primitive types and forward declarations defined earlier in the same generated header (`struct task_struct`, `struct sock`, `__le*`, `__virtio*`, `spinlock_t`, `list_head`, etc.).
- Integrates BPF tooling with kernel subsystems by exposing exact layouts for memory reads and exact function signatures for typed kfunc calls.
- The visible tail is especially relevant for networking/storage/USB/virtio/XDP/XFRM/XHCI tracing, plus newer typed BPF helper and tracepoint surfaces.

Risks:
- Extremely version-sensitive: field order, padding, flexible arrays (`[0]`), `__attribute__((packed))`, and anonymous unions/bitfields must match the target kernel BTF.
- Arch-specific generation matters: this is `riscv/vmlinux.h`, so using it for another architecture can break layout assumptions.
- Driver-private structs such as `virtnet_info`, `xhci_hcd`, `virtio_crypto`, `vsc8531_private` are especially brittle across kernel releases.
- Kfunc declarations being present here does not guarantee runtime availability or verifier acceptance on a given kernel/config.
- Many typedefs are tracepoint or callback signatures only; they are metadata, not callable entry points from arbitrary BPF code.

Study notes:
- Treat this file as schema, not behavior.
- For BPF work, prioritize stable kernel-core types (`vm_area_struct`, `virtio_device`, `virtqueue`, `xdp_frame`, `xfrm_state`) over driver-private internals unless the target program is tightly kernel-version-pinned.
- Pay attention to the end guards/macros: `BPF_NO_KFUNC_PROTOTYPES` controls whether typed kfunc prototypes are emitted, and preserve-access-index handling is explicitly unwound at file end.
- The final kfunc block is the highest-signal part for feature capability discovery: it shows which typed kernel entry points the generated header expects BPF programs to reference.
