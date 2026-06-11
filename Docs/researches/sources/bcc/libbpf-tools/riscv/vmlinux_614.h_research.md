# Research: sources/bcc/libbpf-tools/riscv/vmlinux_614.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bcc/libbpf-tools/riscv/vmlinux_614.h`
Chunk count: 10

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux_614.h/chunk-3b12605cf335-00001-of-00010_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux_614.h/chunk-3b12605cf335-00002-of-00010_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux_614.h/chunk-3b12605cf335-00003-of-00010_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux_614.h/chunk-3b12605cf335-00004-of-00010_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux_614.h/chunk-3b12605cf335-00005-of-00010_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux_614.h/chunk-3b12605cf335-00006-of-00010_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux_614.h/chunk-3b12605cf335-00007-of-00010_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux_614.h/chunk-3b12605cf335-00008-of-00010_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux_614.h/chunk-3b12605cf335-00009-of-00010_research.md` |
| 10 | 2359296-2603959 | `Docs/researches/chunks/sources/bcc/libbpf-tools/riscv/vmlinux_614.h/chunk-3b12605cf335-00010-of-00010_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-3b12605cf335-00001-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux_614.h`

This chunk is the front portion of a generated `vmlinux.h`-style kernel interface header for the `libbpf-tools` RISC-V target. Its purpose is to freeze a large slice of kernel-visible ABI/type information into C so BPF programs and related tooling can compile against kernel layouts, constants, and enum values without including in-tree kernel headers directly.

Important visible setup is in the preamble:
- `#pragma clang attribute push (__attribute__((preserve_access_index)), apply_to = record)` enables CO-RE-friendly field access rewriting when `BPF_NO_PRESERVE_ACCESS_INDEX` is not set.
- `__ksym`, `__weak`, and `__bpf_fastcall` provide compiler/section attributes expected by BPF-side code.
- The file uses a standard include guard `__VMLINUX_H__`.

The bulk of the chunk is generated enum/typedef surface area, not executable logic. Visible areas include:
- Storage and controller constants: `AHCI_*`, `ATA_*`, `NVME_*`, `LIBATA_*`, `board_ids`.
- Networking and rtnetlink/netlink constants: `IFLA_*`, `IFA_*`, `NDA_*`, `RTM_*`, `RTN_*`, `TCP_*`, `UDP_*`, `NETIF_F_*`, `ETHTOOL_*`, `XFRM_*`.
- BPF/BTF/kernel tracing interfaces: `BPF_*`, `BTF_*`, `bpf_func_id`, `bpf_map_type`, `bpf_prog_type`, `bpf_attach_type`, `bpf_link_type`, `bpf_reg_type`, `bpf_arg_type`, `bpf_return_type`.
- Filesystem/memory/scheduler/IRQ state enums: `EXT4_*`, `FOLL_*`, `IRQ_*`, `cpuhp_state`, `compact_result`.
- Compression/crypto/parser internals carried through from kernel-exported types: `ZSTD_*`, `HUF_*`, `FSE_*`, `inflate_mode`, `OID`, ASN.1 enums.

Dependencies and integration role:
- Depends on Clang/GCC attribute support expected by BPF build flows, especially `preserve_access_index`.
- Intended to be included by BPF programs or support code in `libbpf-tools`, giving them exact kernel enum values and eventually struct definitions from the target kernel’s BTF dump.
- Because this is under `riscv/`, it is architecture-specific and likely paired with a kernel-version-specific tool build.

Risks:
- This header is version- and target-coupled. Any mismatch between the runtime kernel and the generated header can break CO-RE assumptions or cause silent semantic drift on constants/enums.
- The file is huge and generated; manual edits are high-risk and likely to be overwritten.
- Many visible enums reflect kernel UAPI/internal values. Some are stable ABI, others are internal implementation details; consumers must know which category they are using.
- The chunk ends mid-enum (`enum dax_driver_type`), so any analysis of later symbols or completeness would be unsafe.

Study notes:
- Treat this as generated kernel schema, not application logic.
- For BPF research, the highest-signal symbols here are the BPF/BTF families plus netdevice/rtnetlink constants, since those commonly gate helper use, attachment type, verifier expectations, and userspace/kernel message encoding.
- The presence of `preserve_access_index` is the key clue that this file supports CO-RE relocation rather than ordinary header inclusion alone.
- If later chunks contain structs, those will matter more than these enums for memory layout and field access analysis.

### Chunk 2: `chunk-3b12605cf335-00002-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux_614.h`

This chunk is a mid-file slice of a generated kernel type header for RISC-V. Its purpose is to mirror kernel enums, typedefs, and selected struct layouts in C so libbpf/BPF-side code can compile against kernel-visible ABI/type names without pulling in the live kernel source tree.

Important visible content:
- Large enum catalog covering many kernel subsystems: networking (`net_device_flags`, `skb_drop_reason`, `xdp_action`, `netdev_*`, `tcp_*`, `nf_*`, `rtnetlink_groups`), storage/filesystems (`req_op`, `pageflags`, `vm_event_item`, `ext4_*`, `nfs*`, `scsi_*`), device/power (`dma_*`, `pm_*`, `regulator_*`, `usb_*`, `pci_*`, `thermal_*`), tracing/BPF/perf (`special_kfunc_type`, `kfunc_ptr_arg_type`, `trace_*`, `perf_*`, `netns_bpf_attach_type`), and arch/RISC-V-specific pieces (`perf_event_riscv_regs`, `kvm_riscv_*`, `sbi_ext_*`, `riscv_iommu_*`).
- Canonical kernel scalar typedefs and aliases: `__u8/__u16/__u32/__u64`, `s32/s64`, `size_t`, `pid_t`, `dma_addr_t`, `netdev_features_t`, `vm_flags_t`, `blk_opf_t`, `vm_fault_t`.
- Kernel helper/container types that BPF C often needs for type resolution: `sockptr_t`/`bpfptr_t`, `atomic_t`, `atomic64_t`, `qspinlock`, `qrwlock`, lock-wrapper helper structs, `Indirect`, `Sector`.
- Compression-library internals embedded in kernel sources: `BIT_*`, `FSE_*`, `HUF_*`, `LZ4_streamDecode_t`, `ZSTD_*`. These indicate the header is broad BTF-derived coverage, not just BPF-facing networking types.

Dependencies and integration role:
- The file depends only on C syntax plus names defined elsewhere in the same generated header; this chunk shows many forward declarations (`struct folio`, `struct buffer_head`, `struct rq`, `struct snd_pcm_substream`, `struct task_struct`) used to keep pointer-bearing structs compilable.
- In the `bcc/libbpf-tools/riscv` path, this header likely serves as the architecture- and kernel-version-pinned type source for eBPF/libbpf tools targeting RISC-V, especially CO-RE-style field/type references and tracepoint/kfunc/perf integration.

Risks:
- Strong kernel-version coupling: enum values such as `skb_drop_reason`, `io_uring_op`, `special_kfunc_type`, and `perf_*` are ABI-sensitive for observability tools and can drift across kernel releases.
- Duplicate/aliased enum values are common here (`EXECMEM_DEFAULT`/`EXECMEM_MODULE_TEXT`, many bit aliases in `pageflags`, negative sentinels like `DL_STATE_NONE = -1`, `MM_CID_UNSET = 4294967295`), so consumers must not assume uniqueness or signedness semantics from names alone.
- The header is huge and mixes unrelated subsystems, increasing compile cost and the chance of name collisions if included widely.
- This is only a chunk, so generator metadata, include guards, and top-level provenance are not visible here.

Study notes:
- Treat it as generated ABI surface, not hand-maintained logic.
- For BPF-relevant reading, prioritize enums/types around `xdp_*`, `netdev_*`, `skb_drop_reason`, `special_kfunc_type`, `kfunc_ptr_arg_type`, `perf_event_riscv_regs`, and the fixed-width integer aliases.
- Ignore most `ZSTD`/`HUF`/`LZ4` internals unless the work item touches kernel compression paths; they matter here mainly because BTF exported them.

### Chunk 3: `chunk-3b12605cf335-00003-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux_614.h`

This chunk is a mid-file slice of a large kernel type mirror header. Its visible role is ABI/layout description, not behavior: it exposes kernel/UAPI structs, unions, bitfields, callbacks, and forward declarations that BPF/libbpf tooling can compile against on RISC-V without including live kernel headers.

Purpose and integration role:
- Provides compile-time layouts for many kernel subsystems visible to BPF programs and supporting tooling: EFI/ACPI tables, device model, block layer, networking, crypto, ATA/SCSI, audit/AppArmor, DMA, and especially BPF-facing contexts.
- The most directly BPF-relevant definitions here are `__sk_buff`, `xdp_md`, `xdp_buff`, `bpf_sock*`, `bpf_sock_ops*`, `bpf_flow_keys`, `bpf_attr`, `bpf_map`, `bpf_link`, `bpf_prog_array`, verifier-state structs such as `bpf_reg_state`/`bpf_func_state`, and RISC-V register snapshots `user_regs_struct` / `pt_regs`.
- For RISC-V specifically, this chunk also includes ISA/firmware/platform state such as `__riscv_*` FP/vector state, RISC-V ACPI MADT/RHCT records (`acpi_madt_aplic`, `acpi_madt_imsic`, `acpi_madt_rintc`, `acpi_table_rhct`), and probe/uprobe register layouts.

Important symbols/configuration patterns:
- Layout-sensitive records rely heavily on bitfields and packing: e.g. DVD auth structs, `rpc_state_t`, many ACPI resource structs, `struct _gpt_header`, `struct acpi_generic_address`, `struct acpi_table_fadt`, `struct acpi_table_rsdp`, AML resource structs.
- Flexible/zero-length tails appear throughout and matter for offset math: `efi_char16_t filename[0]`, `char name[0]`, `entry[0]`, `privdata[0]`, `items[0]`, `value[0]`, `vreg[0]`.
- Callback-heavy kernel interfaces are mirrored structurally, e.g. `Qdisc_ops`, `blk_mq_ops`, `block_device_operations`, `crypto_*_alg`, `ata_port_operations`, `acpi_device_ops`; this is useful for field access but not for invoking behavior from BPF.
- BPF syscall/config surface is represented by `union bpf_attr`, which is the major UAPI control block for map/prog/link operations.
- `struct bpf_ctx_convert` is notable because it codifies prog-type-specific context pairings between user-visible BPF contexts and kernel-native backing structs.

Dependencies visible in the chunk:
- Depends on many earlier typedefs and enums not shown here: fixed-width kernel integer types, endian-tagged types, `efi_status_t`, `ZSTD_*`, `enum bpf_*`, `acpi_*` enums, `blk_*` enums, `pm_message_t`, etc.
- Uses many forward declarations to avoid full definitions while preserving pointer layout: `struct device`, `struct sock`, `struct sk_buff`, `struct net_device`, `struct request_queue`, `struct task_struct`, `struct btf`, `struct bpf_prog`, and many others.
- Several subsystems are cross-linked through shared core types: `struct device`, `struct file`, `struct inode`, `struct sock`, `struct sk_buff`, `struct request`, `struct cgroup_subsys_state`.

Risks and constraints:
- This file is extremely layout-sensitive. Bitfield order, `__attribute__((packed))`, embedded unions, and architecture-sized fields (`long unsigned int`, pointers) make it unsafe to “simplify” or hand-edit.
- Many structs are kernel-internal, not stable UAPI. Anything compiled against them is exposed to kernel-version drift; the filename suggests the header is pinned to one kernel snapshot.
- Flexible-array and zero-length members mean size assumptions are dangerous; consumers should use field offsets rather than `sizeof` for trailing payloads.
- Some mirrored structs include function pointers and internal synchronization fields; they are useful for introspection but should be treated as opaque from BPF-side logic.

Study notes:
- If the research goal is BPF tracing, prioritize `pt_regs`, `__sk_buff`, `xdp_md`, `bpf_sock*`, `bpf_map`, `union bpf_attr`, and verifier-state structs over the large ACPI/EFI/ATA sections.
- If the goal is platform/firmware inspection on RISC-V, focus on `__riscv_*` state structs plus ACPI MADT/RHCT/APLIC/IMSIC records.
- If the goal is storage/block tracing, the dense areas are `blk_mq_*`, `bio*`, `request_queue`-adjacent data, `Scsi_Host`, `ata_*`, and `block_device` / `inode` / `file` relationships.

### Chunk 4: `chunk-3b12605cf335-00004-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux_614.h`

**Purpose**  
This chunk is part of a generated `vmlinux.h`-style kernel type dump for RISC-V, likely derived from Linux 6.14 BTF. Its role is ABI/layout capture, not behavior: libbpf-based tools compile against these struct/enum/type layouts so CO-RE relocations can target kernel data structures without depending on kernel headers at build time.

**Important symbols visible in this chunk**  
The dominant cluster is **BPF kernel internals**:

- Program and verifier state: `bpf_prog`, `bpf_prog_aux`, `bpf_prog_info`, `bpf_prog_stats`, `bpf_verifier_env`, `bpf_verifier_state`, `bpf_subprog_info`.
- Map and link machinery: `bpf_map_info`, `bpf_map_ops`, `bpf_link_info`, `bpf_link_ops`, `bpf_kfunc_desc`, `bpf_kfunc_desc_tab`.
- Runtime data structures: `bpf_ringbuf`, `bpf_ringbuf_map`, `bpf_local_storage*`, `bpf_queue_stack`, `bpf_stack_map`, `bpf_shtab`, `bpf_stab`.
- Attach/tracing objects: `bpf_trampoline`, `bpf_tracing_link`, `bpf_raw_tp_link`, `bpf_perf_link`, `bpf_uprobe*`, `bpf_xdp_link`, `bpf_nf_link`, `bpf_netns_link`.
- BTF metadata: `btf`, `btf_type`, `btf_member`, `btf_record`, `btf_field`, `btf_kfunc_set_tab`, `btf_struct_ops_tab`, `btf_verifier_env`.

A second major cluster is **kernel subsystem ABI/layout spillover** that BPF programs may observe or that the generated BTF happened to include:

- Control groups: `cgroup`, `cgroup_bpf`, `cgroup_root`, `cgroup_subsys`, `css_set`, `cpuset`, `cpuacct`.
- Clocks/power/perf: `clk_*`, `clocksource`, `clock_event_device`, `cpufreq_*`, `cpuidle_*`, `devfreq_*`.
- DMA and buffer sharing: `dma_device`, `dma_chan`, `dma_buf`, `dma_fence`, `dma_resv`, `dma_map_ops`.
- Device model and firmware: `device`, `device_node`, `dev_pm_*`, `devlink_*`, `efi*`.
- Driver-specific layouts appear too, e.g. `e1000_*`, `dw_i2c_dev`, `dw_mci*`, `dw_pcie*`, `dwapb_gpio*`.

**Dependencies and integration role**  
This file depends heavily on types defined earlier in the same generated header: kernel primitives (`spinlock_t`, `list_head`, `rb_node`, `task_struct`, `module`, `net_device`, `pt_regs`, etc.), enums, and forward declarations. The visible function-pointer tables (`bpf_map_ops`, `bpf_link_ops`, `clk_ops`, `dma_buf_ops`, `cpufreq_driver`, etc.) are kernel-internal interface descriptions, included only because BTF captured them. In `libbpf-tools`, the practical integration value is usually struct field access for tracing/profiling BPF code, especially around `bpf_*`, networking, cgroup, and scheduler data.

**Risks**  
- **Version/arch specificity**: this header is tied to a particular kernel build and RISC-V layout; field offsets and even struct presence can change across kernel versions/configs.
- **Generated, not curated**: many structs here are internal-only and not stable UAPI. Using them directly in BPF programs is more fragile than using helper/UAPI-facing structs.
- **Bitfields/packing matter**: examples include many `bool`/bitfield flags and packed wire/firmware structs (`btf_header`, EFI protocol unions, descriptor structs). Misreading layout can break CO-RE assumptions.
- **Chunk is partial**: some types are clearly incomplete in this slice because their referenced enums/helpers/related structs live elsewhere in the file.

**Study notes**  
- If the research target is `libbpf-tools`, prioritize the **BPF/BTF cluster** over the generic driver and firmware structs.
- `bpf_prog`, `bpf_prog_aux`, `bpf_map_ops`, `bpf_verifier_env`, and `btf` are the highest-signal types in this chunk for understanding kernel-side BPF object lifecycle and verification metadata.
- `bpf_link_info` and `bpf_prog_info` mirror the kinds of metadata user space can query, while many `*_ops` tables describe kernel implementation internals rather than a stable user API.
- The breadth of unrelated subsystem structs is a reminder that `vmlinux.h` is a whole-kernel type snapshot; only a small subset is usually relevant to any one tool.

### Chunk 5: `chunk-3b12605cf335-00005-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux_614.h`

This chunk is a mid-file slice of a very large kernel type-definition header. Its visible role is to expose concrete Linux kernel layout information as C structs/unions/enums-compatible declarations, which is typical of `vmlinux.h`-style inputs used by BPF/libbpf tooling. The content is ABI-heavy rather than algorithmic: it mirrors kernel data layouts for many subsystems so probes/programs can compile against named fields and offsets.

Important symbol clusters visible here:
- USB/EHCI: `ehci_hcd`, `ehci_qh`, `ehci_qtd`, `ehci_itd`, `ehci_sitd`, `ehci_regs`, `hc_driver`.
- Block layer scheduling: `elevator_mq_ops`, `elevator_queue`, `elevator_type`.
- ELF/core-dump types: `Elf32_*`, `Elf64_*`, `elf_note_info`, `elf_prstatus`.
- Eventing/polling/tracing: `eventpoll`, `epitem`, `eventfd_ctx`, `event_trigger_*`, `eventfs_*`.
- Network/ethtool: large `ethtool_*` family, `ethnl_request_ops`, flow-dissector/flow-rule structs.
- Filesystems/VFS: major `ext4_*` in-memory and on-disk structures, `export_operations`, `file_operations`, `inode_operations`, `fs_context`, `file_system_type`.
- Networking core and IPv4/IPv6/TCP: `fib*`, `flowi*`, `inet*`, `in_device`, `inet6_dev`, `inet_connection_sock`.
- Device/input/IO subsystems: `hid_*`, `input_*`, `i2c_*`, `gpio_*`, `iio_*`, `io_uring*`.

Dependencies and integration role:
- Nearly every type depends on forward-declared kernel internals such as `struct net_device`, `struct inode`, `struct task_struct`, `struct bio`, `struct sk_buff`, `struct device`, and kernel scalar aliases like `__le32`, `__be16`, `ktime_t`, `dma_addr_t`.
- The header stitches together cross-subsystem layouts needed when BPF programs touch kernel state from many domains, especially networking, storage, filesystems, tracing, and `io_uring`.
- Several families mix user-visible wire/on-disk ABI structs (`ethtool_*`, `elf*`, `ext4_super_block`, `fb_*`, `gpio_v2_*`) with kernel-private runtime structs (`ext4_sb_info`, `eventpoll`, `io_ring_ctx`), so it serves both UAPI and internal layout access.

Risks:
- Layout fragility is the main risk. This file hard-codes field order, bitfields, zero-length/flexible-array tails, packing, and endian-specific storage; any kernel-version drift can invalidate BPF field accesses.
- This chunk contains many variable-tail structs (`foo[0]`, flexible arrays) and packed/on-disk structs (`ext4_*`, `elf*`, `fw_info`, HID descriptors), which are especially sensitive to incorrect size assumptions.
- Bitfields and anonymous unions appear frequently (`ethtool`, `icmpv6`, `io_uring_sqe`, `inet_connection_sock`, `ext4`, `gpio_v2_*`), making CO-RE relocation or manual offset reasoning harder.
- Internal structs such as `ext4_sb_info`, `eventpoll`, `io_ring_ctx`, and `inet_connection_sock` are not stable kernel APIs; using them directly in tooling increases breakage risk across minor releases.

Study notes:
- Treat the file as a generated schema of kernel memory layouts, not handwritten logic.
- For learning, group the chunk by subsystem rather than reading linearly: `EHCI -> ethtool/flow -> ext4/VFS -> net/inet -> io_uring`.
- The densest BPF-relevant runtime objects in this slice are `eventpoll`, `ext4_sb_info`/`ext4_inode_info`, `fib6_info`/`fib_info`, `inet_connection_sock`, and `io_ring_ctx`; these are likely the highest-value types for tracing and observability work.
- On-disk/UAPI structs worth separate study are `ext4_super_block`, `ext4_inode`, `ethtool_*`, `elf*`, `fb_*`, `gpio_v2_*`, and `io_uring_sqe` because they encode externally visible binary formats.

### Chunk 6: `chunk-3b12605cf335-00006-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux_614.h`

Partial generated kernel type header for the `bcc/libbpf-tools` RISC-V target. This chunk is declarative only: it captures kernel struct/union layouts, function-pointer tables, bitfields, and flexible-array members that eBPF programs can compile against. Its value is ABI/type fidelity, not runtime logic.

Purpose and integration role:
- Acts as a `vmlinux.h`-style snapshot of kernel BTF-exposed types for libbpf/BCC tools.
- Lets BPF code reference kernel objects by real layout, especially for tracing/probing fields in live kernel memory.
- This chunk spans many subsystems, so it is effectively a shared schema for cross-subsystem observability.

Important symbols and visible subsystem coverage:
- `io_uring*`, `io_wq*`, `kioctx*`: async I/O and worker infrastructure; useful for tracing request queues, wait paths, cancellations, and per-task ring state.
- `iomap*`, `iommu*`, `iopf*`: filesystem block-mapping and IOMMU fault/domain plumbing; these layouts matter for storage and DMA tracing.
- Networking-heavy section:
  - IPv4/IPv6 protocol state: `ip6_*`, `ipv6_*`, `ip_tunnel*`, `neigh*`, `ndisc*`, `netns_*`, `net`, `rtable`, `rt6_info`.
  - Device plane: `net_device`, `net_device_ops`, `netdev_*queue*`, `packet_type`, `net_protocol`, `net_offload`.
  - Bridge/switching: `net_bridge*`, FDB/VLAN/multicast structs.
  - Netlink and policy/control-plane types: `netlink_*`, `netconfmsg`, `ndmsg`, `ndtmsg`.
- IRQ/interrupt model: `irq_chip`, `irq_desc`, `irq_domain`, `msi_*`; relevant for low-level hardware and interrupt tracing.
- Memory/MM:
  - `mm_struct`, `mm_walk*`, `mmu_notifier*`, `mem_cgroup*`, `lruvec*`, `memblock*`.
  - These are core for page-table, reclaim, notifier, and cgroup memory instrumentation.
- Virtualization/RISC-V:
  - `kvm`, `kvm_vcpu`, `kvm_run`, `kvm_arch`, `kvm_cpu_context`, `kvm_vcpu_arch`, `kvm_pmu`.
  - This is especially relevant because the file is RISC-V-specific and includes guest CSR/context layout.
- Filesystems/storage:
  - ISO9660: `iso_*`, `isofs_*`.
  - JBD2: `journal_*`, `jbd2_*`, `transaction_*`.
  - FAT/MSDOS: `msdos_*`.
  - Loop/MMC/MTD/NVDIMM/netfs: `loop_*`, `mmc_*`, `mtd_*`, `nd_*`, `netfs_*`.
- Security/module/kernel infra:
  - `key*`, `lsm_*`, `module*`, `kernfs*`, `linux_binprm`, `kprobe`.

Dependencies and structure patterns:
- Heavy reliance on forward declarations and cross-links (`struct file`, `task_struct`, `inode`, `sock`, `device`, `work_struct`, etc.), which is normal for generated kernel headers.
- Extensive callback tables (`*_ops`) expose subsystem extension points and are often what BPF tools inspect indirectly.
- Frequent flexible arrays (`[0]`) and packed/bitfield layouts show that exact field offsets matter.

Risks and caveats:
- Layout sensitivity is the main risk. Any kernel-version/config drift can invalidate offsets, especially for bitfields, flexible arrays, and embedded unions.
- Arch specificity matters: this is RISC-V, and the KVM context/CSR pieces are not portable to x86/ARM.
- Many structs are internal kernel implementation details, not stable UAPI. BPF consumers should prefer CO-RE relocations and presence checks where possible.
- Some visible types mix UAPI-ish structs (`sockaddr_in6`, `iocb`, `kvm_run`) with internal kernel-only structs; tools must distinguish “safe to read from userspace ABI assumptions” from “kernel-private layout snapshot”.

Study notes:
- Read this file as a type index, not source code. The most useful approach is to group structs by subsystem and then map them to the specific BPF tool that consumes them.
- Prioritize “anchor” structs with broad reach: `net_device`, `mm_struct`, `kvm_vcpu`, `journal_s`, `mtd_info`, `mmc_host`, `io_uring_task`.
- When researching a tool, focus on embedded pointers, counters, flags, and callback tables; those are the fields most likely to drive probe targets and CO-RE relocations.

### Chunk 7: `chunk-3b12605cf335-00007-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux_614.h`

This chunk is a large, generated kernel-type slice rather than handwritten logic. It exposes concrete layout for hundreds of kernel structs spanning networking, NFS/RPC, device/bus frameworks, memory management, tracing, and synchronization. In practice, its value is ABI/type visibility: tools can compile against named kernel fields without carrying subsystem-local headers.

Important visible symbol groups:
- Networking and routing: `netlink_table`, `nexthop`, `nh_group`, `nh_res_table`, `nf_conn`, `nf_hook_state`, `packet_sock`, `page_pool`, `raw_sock`, `proto`, `proto_ops`.
- NFS/RPC core: a very large cluster around `nfs_client`, `nfs_server`, `nfs_inode`, `nfs_open_context`, `nfs_pgio_header`, `nfs_commit_data`, `rpc_task`, plus many NFSv3/NFSv4 request/response structs (`nfs4_*`, `nfs42_*`, `pnfs_*`).
- Device/bus frameworks: `pci_dev`, `pci_driver`, `platform_driver`, `phy_device`, `phylink`, `regmap`, `regulator_dev`, `nvdimm`, `nvmem_device`.
- Kernel core/tracing: `perf_event`, `perf_buffer`, `rcu_state`, `rcu_node`, `ring_buffer_per_cpu`, `request_queue`, `request`, `proc_dir_entry`.

Dependencies and integration role:
- Almost every definition is pointer-linked into other subsystems, so the header preserves cross-subsystem relationships rather than behavior. For example, NFS structs embed `rpc_task`, `nfs4_sequence_args`, `pnfs_layout_segment`, and credential pointers; perf structs bind `pmu`, task context, mmap buffers, and BPF hooks; PCI/PHY/regmap/regulator structs model driver callback tables and device-owned state.
- The heavy use of callback tables (`*_ops`, `*_driver`, function pointers inside structs) shows this header is meant to mirror kernel extension points exactly, which is especially important for code that reads fields out of live kernel objects.
- Flexible-array and zero-length-array patterns are common: `nh_entries[0]`, `data[0]`, `pages[0]`, `array[0]`. Any consumer must treat these as variable-sized trailing storage, not standalone objects.

Risks:
- Layout fragility is the main risk. These structs are kernel-version- and config-sensitive; even field order, bitfields, or embedded unions can change.
- This chunk contains many synchronization-sensitive members (`spinlock_t`, `mutex`, `seqlock_t`, RCU callbacks, refcounts). Reading such fields from tracing/BPF code can be semantically unsafe even if offsets are correct.
- Multiple structs contain bitfields, anonymous unions, and arch-/subsystem-specific packing (`__attribute__((packed))`, protocol headers, perf/NFS/PCI flags). Those are easy places for CO-RE or offset assumptions to break.
- The NFS area is especially dense and stateful; many structs represent in-flight RPC argument/result envelopes rather than durable objects, so field presence does not imply long lifetime.

Study notes:
- Read this chunk as subsystem maps, not algorithms. Group by family: netfilter/netlink, NFS/RPC/pNFS, PCI/PHY/regmap, perf/RCU/block.
- For ABI-oriented research, prioritize “root” structs that anchor object graphs: `nfs_client`, `nfs_server`, `nfs_inode`, `pci_dev`, `phy_device`, `regmap`, `perf_event`, `request_queue`, `packet_sock`, `rcu_state`.
- Function-pointer tables reveal ownership boundaries quickly. `nfs_rpc_ops`, `pnfs_layoutdriver_type`, `pci_epc_ops`, `phy_driver`, `regulator_ops`, and `proto_ops` are better entry points than leaf payload structs when tracing subsystem behavior.
- Because this file slice is declarative only, behavior questions need matching `.c` users elsewhere; this chunk alone is best for field discovery, object relationships, and version-specific layout inspection.

### Chunk 8: `chunk-3b12605cf335-00008-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux_614.h`

This chunk is a large type-layout catalog: it contains `struct`/`typedef` declarations only, with no executable logic. Its purpose is to expose Linux kernel and UAPI data layouts to code that needs compile-time knowledge of field offsets and embedded relationships, especially on the `riscv` target reflected by this header path.

Important visible symbol families:
- SunRPC/NFS/RPC transport: `rpc_clnt`, `rpc_xprt`, `rpc_rqst`, `rpc_procinfo`, `rpc_program`, `rpc_xprt_ops`, `svc_rqst`, `svc_serv`, `svc_xprt`, `sock_xprt`, `sunrpc_net`.
- Messaging/network plumbing: `rpmsg_*`, `rtnl_*`, `sctp_*`, `tcp_*`, `socket`, `sock_reuseport`, `softnet_data`, `sk_psock`.
- Scheduler/task/arch state: `rq`, `sched_*`, `task_struct`, `thread_info`, `thread_struct`, `sigcontext`, `ucontext`, `rt_sigframe`, `suspend_context`.
- Security/LSM: `seccomp_*`, `security_list_options`, `security_hook_list`, `selinux_*`, `superblock_security_struct`, `task_security_struct`.
- Storage/device stacks: `scsi_*`, `spi_*`, `spi_nor_*`, `sdhci_*`, `sunxi_mmc_*`, `snd_*`, `rtc_*`, `watchdog_*`.
- Core VFS/MM/kernel objects: `super_block`, `super_operations`, `shmem_*`, `shmid_*`, `swap_*`, `shrinker`, `slab`, `srcu_*`.

Dependencies are pervasive and mostly structural: nearly every declaration composes common kernel primitives such as `list_head`, `hlist_head`, `rb_node`, `spinlock_t`, `mutex`, `atomic_t`, `kref`, `callback_head`, `timer_list`, `work_struct`, `sk_buff`, `device`, `inode`, `socket`, `net`, `page`, and `cred`. Behavior is represented indirectly through ops tables like `rpc_xprt_ops`, `svc_xprt_ops`, `rtc_class_ops`, `snd_pcm_ops`, `spi_controller_mem_ops`, and `tcp_congestion_ops`.

Integration role in this repo subset: this header is ABI/binary-tooling support, not product logic. It gives libbpf/BPF-adjacent tooling a concrete snapshot of kernel-visible layouts for a specific kernel/arch combination, including both internal kernel structs and stable user-facing ABI structs such as `statx`, `signalfd_siginfo`, `seccomp_notif*`, `sockaddr_*`, and many ALSA ioctls.

Risks:
- Layout fragility: many structs use bitfields, anonymous unions, zero-length/flexible trailing arrays, and arch-specific state (`sigcontext`, `thread_struct`, `ucontext`), so even minor kernel drift can invalidate offsets.
- Internal-kernel instability: types like `task_struct`, `rq`, `rpc_xprt`, `tcp_sock`, and `selinux_state` are not stable APIs.
- Mixed ABI surface: UAPI and internal-only structs coexist, so consumers must know which layouts are safe to depend on externally.
- Partial-view limitation: this chunk shows declarations only; actual semantics live elsewhere in the kernel sources.

Study notes:
- Treat this file as generated reference data, not hand-maintained design.
- For subsystem research, start from the ops table, then the owning object, then request/packet structs.
- For BPF-oriented use, prefer minimal field touch points because the visible types are broad but highly version-sensitive.

### Chunk 9: `chunk-3b12605cf335-00009-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux_614.h`

**Purpose**

This chunk is a generated kernel type-layout header, not handwritten logic. It exposes ABI-relevant structs, typedefs, and callback tables for a RISC-V Linux 6.14 kernel shape, so BPF/libbpf-side code can compile against kernel data layouts. In this slice, the visible focus is kernel subsystem state rather than algorithms.

**Important symbols and visible structure**

- Thermal management: `thermal_cooling_device`, `thermal_governor`, `thermal_instance`, `thermal_trip`, `thermal_zone_device`, `thermal_zone_device_ops`, `thermal_zone_params`. These show the core thermal model: zones, trips, governors, cooling devices, and per-trip instances. `thermal_zone_device` ends with flexible storage via `trips[0]`.
- Time/timer internals: `time_namespace`, `timekeeper`, `timer_base`, `timerfd_ctx`, `tick_sched`, `tmigr_*`, `timer_list_iter`, `timens_offsets`. These are scheduler/timekeeping-facing layouts with many sequencing, locking, and expiry fields.
- kTLS: `tls_context`, `tls_sw_context_rx`, `tls_sw_context_tx`, `tls_strparser`, `tls_prot_info`, and the `tls12_crypto_info_*` family. This shows both crypto material layout and runtime state for TX/RX processing, async offload, and socket integration.
- Tracing/ftrace schema: `trace_array`, `trace_buffer`, `trace_event_call`, `trace_event_class`, `trace_event_file`, `trace_event_fields`, `tracepoint`, `tracer`, plus a very large family of `trace_event_data_offsets_*` and `trace_event_raw_*` structs. This is the dominant subsystem in the chunk.
- TTY/UART: `tty_driver`, `tty_struct`, `tty_operations`, `tty_ldisc_ops`, `uart_8250_port`, `uart_ops`, `uart_driver`, `uart_state`. These expose line discipline, driver callbacks, and serial-port runtime state.
- Uprobe/trace probe internals: `uprobe`, `uprobe_task`, `trace_uprobe`, `trace_probe`, `trace_probe_event`, `traceprobe_parse_context`.
- USB core and transport: `urb`, `usb_request`, `usb_hcd`, `usb_device`, `usb_interface`, `usb_host_endpoint`, `usb_gadget`, `usb_driver`, `usb_udc`, descriptor structs (`usb_device_descriptor`, `usb_config_descriptor`, `usb_endpoint_descriptor`, CDC descriptors), plus mass-storage/UAS state like `us_data`, `uas_dev_info`.

**Dependencies**

This file is highly cross-linked to kernel core types defined elsewhere in the same generated header: `list_head`, `device`, `task_struct`, `sock`, `sk_buff`, `mutex`, `spinlock_t`, `work_struct`, `completion`, `rb_node`, `ida`, `seqcount_t`, `module`, `file`, `inode`, `net_device`, and many subsystem enums. Many visible structs also embed callback vtables, so behavior is represented indirectly through function-pointer signatures rather than implementations.

A recurring trace-event pattern is visible:
- `trace_event_data_offsets_*` carries metadata for dynamic string/blob fields.
- `trace_event_raw_*` carries the fixed event record prefix plus `__data_loc_*` fields and trailing `char __data[0]`.

**Integration role**

Within `bcc/libbpf-tools`, this header is the kernel layout contract. It lets architecture/version-specific BPF code refer to kernel struct fields by name and offset. The tracing-related records are especially important because they define tracepoint payload shapes; the USB, TTY, TLS, and thermal structs provide stable-enough field maps for introspection if a tool targets those subsystems.

**Risks**

- Very version- and arch-sensitive: field order, bitfields, and embedded structs must match the target kernel exactly.
- Heavy use of flexible/zero-length tails (`[0]`, `char __data[0]`) means consumers must treat these as variable-length records, not fixed-size buffers.
- `__attribute__((packed))` on USB descriptor structs indicates wire-format layout; incorrect assumptions about alignment would break parsing.
- Callback-heavy structs (`*_ops`, `tracer`, `usb_gadget_ops`, `tty_operations`, `uart_ops`) describe interfaces, not directly readable business logic.
- Anonymous unions/bitfields in TLS, timer migration, trace, and USB areas make naive field access brittle.

**Study notes**

- Treat this chunk as a schema catalog. The main value is knowing which kernel subsystems are represented and how event/runtime state is laid out.
- For tracing, learn one record pattern well instead of memorizing each event: fixed header + `__data_loc_*` indirection + trailing payload.
- For protocol descriptors (`usb_*_descriptor`, CDC descriptors), packed layout matters more than runtime linkage.
- For runtime kernel objects (`tty_struct`, `usb_device`, `tls_context`, `thermal_zone_device`), locks, lists, refcounts, and callback pointers are the fields that best signal lifecycle and integration points.

### Chunk 10: `chunk-3b12605cf335-00010-of-00010`

## `sources/bcc/libbpf-tools/riscv/vmlinux_614.h` (partial chunk)

This chunk is part of a large generated kernel type header, not normal handwritten logic. Its purpose is to expose kernel ABI/type metadata to BPF/libbpf tooling, especially for CO-RE-style field access and for validating helper/kfunc signatures at compile time.

Important visible content:
- Large families of kernel `struct` definitions for subsystems including USB (`usbdevfs_*`, `usbhid_device`), virtio (`virtio_*`, `vring*`, `virtnet_info`), VM/MM (`vm_area_struct`, `vm_fault`, `vmap_*`), XDP/XSK (`xdp_*`, `xsk_*`), IPsec/XFRM (`xfrm_*`), xHCI (`xhci_*`), workqueues (`worker*`, `workqueue_struct`), and many others.
- Many callback typedefs and function-pointer APIs that describe kernel extension points and tracepoint signatures, especially the long `btf_trace_*` typedef block.
- The `/* BPF kfuncs */` section declares many `extern ... __weak __ksym` symbols such as `bpf_task_from_pid`, `bpf_dynptr_*`, `bpf_iter_*`, `bpf_xdp_*`, and crypto/cgroup/task helpers. These are the most directly BPF-relevant items in this chunk.
- Configuration guards at the end matter: `BPF_NO_KFUNC_PROTOTYPES` suppresses kfunc prototypes, and `BPF_NO_PRESERVE_ACCESS_INDEX` closes a `#pragma clang attribute pop`, which is part of CO-RE field-relocation support.

Dependencies and ABI details:
- The file depends on many kernel scalar aliases and annotations already defined elsewhere in the header, e.g. `__le32`, `__virtio16`, `compat_caddr_t`, `spinlock_t`, `struct sk_buff`, `struct task_struct`.
- Endianness and wire-layout types are explicit in protocol/device structs (`__le*`, `__virtio*`, `__be*`), which is important for BPF readers inspecting raw kernel or device-facing data.
- Several structs use zero-length trailing arrays (`foo[0]`) and `__attribute__((packed))`, reflecting exact kernel/UAPI layout rather than idiomatic C.

Integration role:
- In `libbpf-tools`, this header is typically included by BPF programs so they can name kernel structs, follow nested fields, and reference kfunc prototypes without pulling live kernel headers.
- The visible kfunc declarations are especially relevant for newer BPF features such as dynptrs, iterators, task/cgroup references, XDP metadata, and object lifecycle helpers.

Risks:
- Version coupling is the main risk: this is clearly tied to a specific kernel snapshot (`vmlinux_614`), so field layouts or kfunc availability can diverge on other kernels.
- Because it is generated and huge, manual edits are risky and likely to be overwritten.
- Subtle ABI traps are visible: packed structs, flexible/zero-length arrays, architecture- and compat-specific layouts (`*32` variants), and device/protocol endianness fields.
- The broad namespace can mask where a symbol truly originates; when studying a BPF program, treat this header as a flattened mirror of kernel BTF, not as authoritative subsystem documentation.

Study notes:
- For BPF work, prioritize the end-of-file kfunc prototype block and the exact structs your program touches; most of the rest is passive type inventory.
- When tracing data paths, use subsystem clusters in this chunk: virtio/vring for paravirtual devices, `xdp_*`/`xsk_*` for packet fast paths, `xfrm_*` for IPsec state, and `xhci_*` for USB host controller internals.
- If a BPF program accesses one of these structs, verify that the accessed fields are actually present in this generated header version rather than assuming upstream kernel docs match exactly.
