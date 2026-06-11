# Research: sources/bcc/libbpf-tools/powerpc/vmlinux.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bcc/libbpf-tools/powerpc/vmlinux.h`
Chunk count: 12

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bcc/libbpf-tools/powerpc/vmlinux.h/chunk-94cd19c5955f-00001-of-00012_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bcc/libbpf-tools/powerpc/vmlinux.h/chunk-94cd19c5955f-00002-of-00012_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bcc/libbpf-tools/powerpc/vmlinux.h/chunk-94cd19c5955f-00003-of-00012_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bcc/libbpf-tools/powerpc/vmlinux.h/chunk-94cd19c5955f-00004-of-00012_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bcc/libbpf-tools/powerpc/vmlinux.h/chunk-94cd19c5955f-00005-of-00012_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bcc/libbpf-tools/powerpc/vmlinux.h/chunk-94cd19c5955f-00006-of-00012_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bcc/libbpf-tools/powerpc/vmlinux.h/chunk-94cd19c5955f-00007-of-00012_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bcc/libbpf-tools/powerpc/vmlinux.h/chunk-94cd19c5955f-00008-of-00012_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bcc/libbpf-tools/powerpc/vmlinux.h/chunk-94cd19c5955f-00009-of-00012_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bcc/libbpf-tools/powerpc/vmlinux.h/chunk-94cd19c5955f-00010-of-00012_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bcc/libbpf-tools/powerpc/vmlinux.h/chunk-94cd19c5955f-00011-of-00012_research.md` |
| 12 | 2883584-3098284 | `Docs/researches/chunks/sources/bcc/libbpf-tools/powerpc/vmlinux.h/chunk-94cd19c5955f-00012-of-00012_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-94cd19c5955f-00001-of-00012`

## `sources/bcc/libbpf-tools/powerpc/vmlinux.h` (chunk 1/12)

**Purpose:** This is a generated kernel type/constant header for PowerPC BPF builds. The opening pragmas and macros set up CO-RE-friendly compilation, and the bulk of the chunk is a flattened dump of kernel enums/typedefs that lets libbpf-based tools compile against kernel ABI-relevant names without pulling normal kernel headers.

**Important symbols/configuration:**
- `#pragma clang attribute push(... preserve_access_index ...)` guarded by `BPF_NO_PRESERVE_ACCESS_INDEX`: enables CO-RE field relocation semantics when compiling with Clang.
- Attribute helpers: `__ksym`, `__weak`, `__bpf_fastcall`.
- Large families of exported constants for:
  - BPF ABI and verifier-facing values: `bpf_cmd`, `bpf_prog_type`, `bpf_attach_type`, `bpf_map_type`, `bpf_func_id`, `bpf_reg_type`, `bpf_return_type`, `BPF_F_*`, `BTF_*`.
  - Kernel subsystems commonly referenced by tracing tools: networking (`IFLA_*`, `RTM_*`, `TCP_*`, `UDP_*`, `NETDEV_*`), block/storage (`ATA_*`, `AHCI_*`, `NVME_*`, `SIL24_*`, `MV_*`), tracing/ftrace (`TRACE_*`, `FTRACE_*`, `TP_ERR_*`), PowerPC/platform-specific firmware and PMU surfaces (`OPAL_*`, `KVMPPC_*`, many `PM_*` counters).
- Typed enums/typedefs visible in this chunk include compression and driver-related ABI types such as `ZSTD_ErrorCode`, `BIT_DStream_status`, `phy_interface_t`, `socket_state`, `e1000_*`, `ext4_iget_flags`, `xfs_lookup_t`.

**Dependencies:** This header depends on Clang attribute support and on the kernel BTF schema it was generated from. It is not a normal handwritten API header; its content reflects a specific kernel/arch BTF snapshot.

**Integration role:** In `libbpf-tools`, `vmlinux.h` is the canonical compile-time view of kernel symbols/types for BPF programs. This PowerPC variant exists so PowerPC-targeted tools can resolve kernel enums, flags, and type names exactly as seen by that architecture’s BTF, which is important for CO-RE and for attaching to tracing/network/storage interfaces.

**Risks:**
- Strongly version-coupled: if the runtime kernel BTF diverges from the generated header, enums/flags/types can drift.
- Architecture-specific: this PowerPC file should not be mixed with another arch’s `vmlinux.h`.
- Generated and enormous: manual edits are brittle and likely to be overwritten.
- Naming collisions/noise are already visible (`___2`, `___3` suffix patterns), which suggests generated disambiguation and makes direct human use error-prone.
- This chunk is constants-heavy; actual struct layouts are likely in later chunks, so ABI understanding is incomplete from this slice alone.

**Study notes:** Treat this file as generated ABI inventory, not business logic. For research, focus on the subsystem slices relevant to the tool being studied:
- BPF/libbpf-facing enums near `bpf_*`, `BPF_*`, `BTF_*`.
- Netlink/network tracing surfaces near `IFLA_*`, `RTM_*`, `TCP_*`, `NETDEV_*`.
- PowerPC-specific observability/platform areas near `OPAL_*`, `KVMPPC_*`, `PM_*`.
Ignore most unrelated constant families unless the target tool touches that subsystem.

### Chunk 2: `chunk-94cd19c5955f-00002-of-00012`

## `sources/bcc/libbpf-tools/powerpc/vmlinux.h`

This chunk is an autogenerated kernel-type header slice, almost entirely enum constants extracted for BPF-side compilation. In this partial view, it serves as a numeric ABI map rather than business logic: symbolic names for kernel states, flags, commands, IDs, and register indexes that BPF/libbpf tools can compile against on PowerPC.

Important visible symbols are clustered by subsystem. BPF/verifier-facing pieces include `enum bpf_type_flag`, `bpf_tramp_prog_type`, `kfunc_ptr_arg_type`, and `special_kfunc_type`, which describe verifier pointer semantics, trampoline kinds, and special kfunc argument contracts. Networking/control-plane coverage is very broad: `devlink_attr`, `devlink_command`, `ethtool_link_mode_bit_indices`, `xdp_action`, `net_device_flags`, `skb_drop_reason`, `nf_*`, `rtnetlink_groups`, and `xfrm_*` enums expose netlink/UAPI and packet-path state. Storage, MM, and scheduler-related constants include `req_op`, `pageflags`, `vm_event_item`, `io_uring_op`, `io_uring_register_op`, `work_flags`, `migrate_reason`, and many NFS/XFS enums. PowerPC-specific integration points are especially notable here: `perf_event_powerpc_regs`, `instruction_type`, `powerpc_regset`, `rtas_function_index`, `opal_msg_type`, and `hv_*` enums are architecture-relevant and likely matter to tracing/profiling tools on this target. There are also ABI-sensitive typedef aliases such as `gro_result_t`, `irqreturn_t`, `netdev_tx_t`, `rx_handler_result_t`, and `hv_protocol_t`.

Dependencies are implicit rather than included in this chunk: consumers depend on these numeric values matching the kernel BTF/UAPI snapshot used to generate the file. The header also preserves storage-size details in places, e.g. enums tagged with `__attribute__((mode(byte)))`, and carries 64-bit flag values in enums like `hmm_pfn_flags` and `perf_callchain_context`, which matters for BPF C code that compares raw bit patterns.

Its integration role is to let BPF programs and helper-side code use named kernel constants instead of hardcoded integers when decoding tracepoints, testing state flags, or matching kernel-side enum values. In practice, this chunk is the glue between generated kernel metadata and libbpf-tools source that needs exact PowerPC/kernel-specific constants.

Risks are mostly ABI and generation related. This chunk starts mid-enum (`RET_PTR_TO_BTF_ID_TRUSTED`) and ends mid-enum (`XFS_`), so it is not standalone-compilable. The generator has resolved naming collisions with suffixed identifiers like `___2`, `___6`, etc., which are easy to misuse and indicate duplicate source enum names across subsystems. Many enums are bitmasks rather than ordinals (`*_flags`, `*_bits`, `*_mask`), so mixing families or treating them as linear values would silently break logic. Because this is a generated kernel snapshot, any mismatch with the runtime kernel can invalidate numeric comparisons.

Study notes: read this file by subsystem, not linearly. Track the common sentinel patterns (`*_MAX`, `__*_MAX`, `*_COUNT`, `*_LAST`), distinguish flag enums from state enums, and pay extra attention to PowerPC-specific register/perf/firmware namespaces because they are the most architecture-coupled content in this slice.

### Chunk 3: `chunk-94cd19c5955f-00003-of-00012`

## `sources/bcc/libbpf-tools/powerpc/vmlinux.h`

This chunk is a generated kernel type/ABI surface for PowerPC, not handwritten library logic. Its purpose is to mirror kernel BTF/type layouts so `libbpf-tools` programs can compile CO-RE-aware BPF code against concrete kernel structs, enums, unions, and typedef aliases without depending on full kernel headers at build time.

Important symbols in this slice are the type families rather than algorithms:
- Primitive/kernel aliases: dense `typedef` coverage for fixed-width ints, kernel scalar aliases, endian-tagged integers, filesystem types, lock wrappers, and userspace-visible structs like `sigset_t`, `timespec64`, `mq_attr`, `open_how`.
- PowerPC/arch ABI: `user_pt_regs`, `pt_regs`, `__arch_ftrace_regs`, `mm_context_t`, OPAL error/event structs, and PowerPC page-table/register wrappers (`pgd_t`, `pte_t`, `pmd_t`, `pud_t`).
- Core kernel object model: `device`, `kobject`, `inode`, `file`, `address_space`, `block_device`, `Scsi_Host`, ATA/AHCI types, wait/lock primitives, work/timer/completion structs.
- Networking and packet contexts: `sk_buff`, `sock`, `sock_common`, `Qdisc`, `xdp_md`, `xdp_buff`, `bpf_sock`, `bpf_flow_keys`, plus tc/qdisc and socket-layer supporting types.
- BPF ABI surface: `union bpf_attr`, `bpf_map`, `bpf_prog`, `bpf_link`, `bpf_map_ops`, `bpf_link_ops`, verifier-facing types like `bpf_reg_state`, `bpf_func_state`, `bpf_insn_aux_data`, and context-conversion glue in `bpf_ctx_convert`.
- Binary/compression/tooling-relevant structs: FSE/HUF/LZ4/ZSTD decode state structs and EFI/GPT/DVD/TPM layout structs, which matter for exact binary layout rather than behavior.

Dependencies are almost entirely intra-header. Many structs here rely on forward declarations and enums defined elsewhere in `vmlinux.h` or outside this chunk, for example kernel subsystems (`task_struct`, `net_device`, `module`, `vm_area_struct`) and enum types such as BPF attach/prog kinds, ATA policies, block-layer states, and ZSTD internal enums. This means the chunk is not meaningful as a standalone header; its value is as one segment of a full generated type database.

Its integration role is broad but specific: it provides the structural contracts BPF programs and low-level tracing tools need when reading kernel memory, accessing context fields, or matching syscall/map/program ABI layouts on PowerPC. The concentration of BPF-facing structs in the latter part of the chunk suggests this file is especially important for tracing, packet inspection, map/program introspection, and verifier-compatible field access.

Risks and caveats:
- Layout sensitivity is the main risk. Bitfields, packed structs, zero-length/flexible trailing arrays, endian-tagged fields, and architecture-sized aliases make accidental reuse outside CO-RE/BTF contexts brittle.
- This file is kernel-version-specific. Any consumer that assumes stability of field order, padding, or presence across kernels can break silently.
- Several large subsystem structs (`sk_buff`, `sock`, `bpf_prog_aux`, `Qdisc`, block-layer types) are partial dependency hubs; reading them without the rest of the header can hide required enums or related helper types.

Study notes:
- Read this as an ABI map, not implementation code.
- For BPF work, anchor on `union bpf_attr`, `bpf_map`, `bpf_prog`, `bpf_link`, `bpf_ctx_convert`, `__sk_buff`, `xdp_md`, and `pt_regs`.
- For kernel-subsystem tracing, the useful clusters in this chunk are networking (`sk_buff`/`sock`), block I/O (`bio`, `request_queue`, `blk_mq_*`), storage (`Scsi_Host`, `ata_*`, `ahci_*`), and VFS (`inode`, `file`, `address_space`).

### Chunk 4: `chunk-94cd19c5955f-00004-of-00012`

## `sources/bcc/libbpf-tools/powerpc/vmlinux.h` (chunk)

- **Purpose:** This is a generated PowerPC `vmlinux.h` slice exposing kernel BTF-derived type layouts to libbpf/BPF tooling. This chunk is mostly kernel internal ABI surface for BPF, BTF, tracing, networking, scheduling, cgroups, and assorted subsystem structs. The repeated `long: 64;` entries are layout-preserving anonymous bitfields/padding from BTF translation, not business logic.

- **Important symbols visible here:** Core BPF runtime and map types include `bpf_ringbuf_hdr`, `bpf_ringbuf_map`, `bpf_shtab`, `bpf_stab`, `bpf_stack_map`, `bpf_storage_blob`, `bpf_timer`, `bpf_token`, `bpf_xdp_link`, `bpf_xfrm_state`, and helper payload structs like `bpf_sock_tuple`, `bpf_tcp_sock`, `bpf_tunnel_key`. Verifier internals are heavily represented by `bpf_verifier_env`, `bpf_verifier_ops`, `bpf_verifier_state`, `bpf_subprog_info`, and `bpf_subprog_arg_info`. Struct-ops support is also central: `bpf_struct_ops`, `bpf_struct_ops_desc`, `bpf_struct_ops_map`, `bpf_struct_ops_value`, plus concrete ops carriers like `tcp_congestion_ops` and `bpf_struct_ops_tcp_congestion_ops`.

- **BTF and reflection layer:** `btf`, `btf_header`, `btf_type`, `btf_member`, `btf_param`, `btf_array`, `btf_enum`, `btf_enum64`, `btf_record`, `btf_field`, `btf_field_info`, `btf_struct_ops_tab`, and `btf_verifier_env` define the metadata system that powers CO-RE, typed kfuncs, struct-ops, and verifier-side type reasoning. `bpf_struct_ops` depends directly on BTF models (`btf_func_model`, `btf_type`, `btf_member`) to validate and materialize kernel function tables.

- **Tracing and trampoline integration role:** `bpf_tramp_link`, `bpf_tracing_link`, `bpf_trampoline`, `bpf_tramp_image`, `bpf_trace_run_ctx`, `bpf_tramp_run_ctx`, `bpf_uprobe`, `bpf_uprobe_multi_link`, and `uprobe_consumer` show how BPF programs attach to kernel/user execution points. These types connect BPF links, generated trampoline code, cookies, and run context propagation.

- **Networking integration role:** The chunk exposes BPF-facing network state carriers such as `sk_psock_progs`, `bpf_shtab_elem`, `bpf_tcp_iter_state`, `bpf_udp_iter_state`, `bpf_unix_iter_state`, `bpf_tcp_req_attrs`, and `bpf_sockopt_buf`. `tcp_congestion_ops` is especially important because BPF struct-ops can implement congestion control by filling a typed kernel vtable.

- **Wider kernel context included:** Because `vmlinux.h` is generated from whole-kernel BTF, unrelated but ABI-relevant subsystem structs also appear here: bridge/multicast (`br_ip`, `br_mdb_entry`), block/storage (`bsg_device`, `bsg_job`, `buffer_head`, `bucket_table`), media (`cdrom_device_info`, `cdrom_device_ops`), scheduling (`cfs_bandwidth`, `cfs_rq`, `sched_avg`), and cgroups (`cgroup_bpf`, `cgroup`, `cftype`). These are not necessarily used by one tool directly, but they are available for CO-RE field access if a BPF program references them.

- **Dependencies:** This slice depends on many forward-declared kernel types and common primitives: `bpf_map`, `bpf_prog`, `bpf_link`, `sock`, `module`, `mutex`, `spinlock_t`, `atomic_t`, `refcount_t`, `work_struct`, `callback_head`, `list_head`, `hlist_*`, `seq_*`, `task_struct`, and networking/block-layer types. It is therefore a type-compatibility header, not a self-contained C module.

- **Risks:** Flexible arrays (`data[0]`, `maps[0]`, `buckets[0]`, `fields[0]`) and anonymous padding make direct size assumptions fragile. Internal structs like `bpf_verifier_env`, `bpf_trampoline`, `bpf_struct_ops_map`, and `cgroup` are kernel-version-sensitive; tools should prefer CO-RE field relocation over hardcoded offsets. The many anonymous `long: 64;` placeholders mean manual reading is error-prone and should not be mistaken for meaningful fields.

- **Study notes:** For learning, this chunk is most useful if read in layers: first BTF metadata (`btf*`), then BPF verifier/runtime (`bpf_verifier_*`, `bpf_subprog_*`), then attachment machinery (`bpf_tramp*`, `bpf_uprobe*`), then struct-ops (`bpf_struct_ops*`, `tcp_congestion_ops`). The appearance of many non-BPF subsystem structs is a reminder that `vmlinux.h` mirrors kernel-wide type information, not just the minimal API surface a specific tool consumes.

### Chunk 5: `chunk-94cd19c5955f-00005-of-00012`

## `sources/bcc/libbpf-tools/powerpc/vmlinux.h`

This chunk is a generated kernel type header, not handwritten logic. Its purpose is to expose kernel data layouts, enums, callback signatures, and flexible-array/bitfield structure shapes to BPF/libbpf tooling so probes can compile CO-RE/BTF-aware field accesses against a PowerPC kernel ABI. The visible slice is heavily biased toward kernel subsystem model types rather than helper APIs: cgroups, cpufreq/cpuidle/cpuset, device-mapper, DMA/DAX/devlink, ethtool/netdevice control paths, ext4, EHCI, framebuffer, Fibre Channel, ftrace, and many driver-private structs.

Important symbols/configuration in this chunk are the large “contract” structs that encode subsystem ABI shape: `cgroup`, `cgroup_root`, `cgroup_subsys`, `css_set`, `cpufreq_policy`, `cpuidle_device`/`cpuidle_driver`, `dm_table`/`dm_target`/`dm_io`, `dma_device`/`dma_chan`/`dma_buf`/`dma_fence`, `devlink` plus its `*_ops` and port/resource/trap structs, `ethtool_ops` plus many request/reply structs, `ext4_sb_info`, `ext4_inode_info`, `ext4_super_block`, `ehci_hcd`, `fb_info`, `fc_host_attrs`, `ftrace_ops`, and PowerPC-specific performance/CPU types such as `mmcr_regs`, `cpu_hw_events`, `cpu_spec`, `dt_cpu_feature`, `fadump_*`, and `coprocessor_*`. Repeated callback tables (`*_ops`, `*_operations`, `*_template`) matter because BPF tooling often keys off their presence and field offsets when walking kernel objects. The frequent `long: 64;` anonymous padding/bitfield markers and many zero-length/flexible arrays (`foo[0]`, `data[0]`, `ranges[0]`) are especially ABI-relevant.

Dependencies are entirely structural in this chunk: nearly every major type links to kernel core objects like `struct device`, `inode`, `dentry`, `super_block`, `net_device`, `task_struct`, `work_struct`, `list_head`, `rb_root`, `xarray`, `callback_head`, `mutex`, `spinlock_t`, and subsystem-private forward declarations. Integration-wise, this header is the glue between libbpf-based tracing code and live kernel memory layouts: tools can read cgroup membership and stats, scheduler/perf state, device-mapper I/O context, network/ethtool/devlink state, ext4 internals, DMA fences/buffers, or driver-private adapter state without shipping per-kernel handwritten headers.

Risks in this chunk are mostly stability and interpretation risks. Because this is generated from kernel BTF, many structs are enormous and version-sensitive; fields in handwritten BPF programs that are not guarded with CO-RE relocations can break across kernels. Driver-private structs like `e1000_adapter`, `ehci_hcd`, `ext4_sb_info`, and `fc_host_attrs` are especially unstable compared with UAPI structs like `ethtool_cmd`, `ethtool_link_ksettings`, `epoll_event`, `elf64_*`, or `fat_boot_sector`. The visible anonymous padding and bitfields mean alignment assumptions are dangerous, particularly on PowerPC. Flexible-array members and nested unions (`dma_buf`, `dev_pagemap`, `ethtool_*`, `e1000_*`, `ext4_fc_*`) also make `sizeof`-style reasoning brittle. Some types are “safe_rcu” reduced views (`cgroup__safe_rcu`, `css_set__safe_rcu`, `dentry__safe_trusted`), which suggests consumers should prefer minimal field access in RCU contexts.

Study notes: treat this file as a searchable schema, not as source logic. For research, cluster by subsystem rather than reading linearly. The most useful anchors in this chunk are: cgroup/cpuset hierarchy (`cgroup*`, `css_set`, `cpuset`), CPU power/perf (`cpufreq_*`, `cpuidle_*`, `cpu_hw_events`, `cpu_spec`), storage/filesystem internals (`dm_*`, `ext4_*`, `fat_*`, `dax_*`), networking control planes (`devlink_*`, `ethtool_*`, `dst_*`, `fib6_*`), and hardware-driver state (`e1000_*`, `ehci_*`, `ds1307`, `exar8250`). For BPF-oriented work, prioritize stable kernel-core structs and BTF-relocatable field access over deep driver-private layouts.

### Chunk 6: `chunk-94cd19c5955f-00006-of-00012`

## `sources/bcc/libbpf-tools/powerpc/vmlinux.h` (chunk)

- **Purpose**: This chunk is a large slice of an auto-generated kernel type header for PowerPC. It preserves C struct layouts, unions, bitfields, and callback signatures that libbpf/BPF-side code can use for CO-RE-style field access and ABI-aware introspection. The visible range is layout-heavy rather than algorithmic.

- **Important symbols / configuration surfaces**: The chunk spans many kernel subsystems:
  - Routing and packet path types: `fib6_*`, `fib_*`, `flowi{4,6}`, `flow_action*`, `flow_dissector_key_*`, `inet_frag_queue`, `ip_tunnel*`, `ip6_tnl`, multicast/address structs like `ifmcaddr6`, `inet6_ifaddr`, `in_ifaddr`.
  - VFS / file APIs: `file_operations`, `inode_operations`, `fs_context`, `fs_parameter*`, `iomap*`, `file_lock*`, `file_system_type`.
  - Tracing / perf: `trace_iterator`, `ftrace_*`, `pmu`, `imc_pmu`, `hw_perf_event`, `hwlat_entry`.
  - Async I/O: a very large `io_uring` surface including `io_ring_ctx`, `io_kiocb`, `io_uring_sqe`, `io_uring_cqe`, buffer/resource registration structs, timeout/poll/wq helpers.
  - RDMA/InfiniBand: `ib_device_ops`, `ib_device`, `ib_qp`, `ib_cq`, `ib_mr`, `ib_flow_*`, `ib_port_*`.
  - IOMMU and virtualization/powerpc platform types: `iommu_*`, `iopf_*`, `hv_*`, `hvc_*`, `hvsi_*`, `fw_dump`, PowerPC option vectors, `iommu_table*`.
  - Device/input/HID/I2C areas: `hid_*`, `input_*`, `i2c_*`.
  - Storage/driver ABI structs: `ipr_*` controller/queue/dump structs.

- **Dependencies**: Nearly every type depends on core kernel primitives already declared elsewhere in the header: `list_head`, `hlist_*`, `rb_node/root`, `xarray`, `spinlock_t`, `mutex`, `refcount_t`, `callback_head`, `work_struct`, `timer_list`, `net_device`, `sock`, `sk_buff`, `file`, `inode`, `device`, `module`. This file is acting as a flattened dependency graph of kernel BTF-visible types.

- **Integration role**: For `bcc/libbpf-tools`, these definitions are the architecture-specific contract between userspace BPF programs and the running kernel’s data layouts. Tools that inspect sockets, routes, files, perf events, io_uring state, or device/kernel tracing data can only safely read fields when these layouts match the target kernel ABI closely enough.

- **Risks**:
  - Layout sensitivity is extreme: flexible arrays (`[0]`), packed structs, anonymous unions, and bitfields (`u8 ...:1`, mixed-endian fields) are everywhere.
  - This chunk is architecture- and kernel-version-coupled; stale headers can silently misread kernel memory.
  - Many structs embed function pointers and opaque subsystem-private pointers; useful for type identity, but dangerous if consumers assume semantics from layout alone.
  - Partial-view caveat: this chunk begins mid-struct and ends mid-struct (`ipr_ioa_cfg`), so some surrounding context and complete type ownership rules are not visible here.

- **Study notes**:
  - Treat this file as a schema, not implementation.
  - The most relevant clusters for BPF tooling are usually networking (`fib*`, `flow*`, `inet*`), tracing/perf (`ftrace_*`, `pmu`, `hw_perf_event`), and async I/O (`io_ring_ctx`, `io_kiocb`, `io_uring_sqe/cqe`).
  - When reading any field, check for embedded unions/bitfields first; many “same” structs encode multiple subsystem modes in one layout.
  - PowerPC-specific runtime surfaces are visible in `hv_*`, `hvc_*`, option-vector, and IOMMU table structures, which matter for architecture-specific tooling and crash/debug environments.

### Chunk 7: `chunk-94cd19c5955f-00007-of-00012`

## `sources/bcc/libbpf-tools/powerpc/vmlinux.h`

This chunk is a mid-file slice of an auto-generated kernel type mirror for PowerPC, meant to give libbpf/BPF programs exact struct layouts and enums from the target kernel BTF. Its role is ABI description, not behavior: nearly everything here is a struct/typedef/function-pointer contract that other BPF-side code can read with CO-RE. The visible span is especially broad, covering storage (`ipr_*`, ISOFS, JBD2, MD RAID), networking (`ipv6_*`, `net`, `net_device`, bridge, neighbour, netlink, conntrack), interrupts (`irq_*`, MSI), module metadata, memory management (`mm_struct`, `mmu_*`, memcg, memblock), KVM/PowerPC virtualization, NVDIMM, and assorted driver/user-kernel ABI structs.

Important symbols are the large subsystem anchor structs and ops tables that define integration points: `irq_chip` / `irq_domain` / `irq_desc` for interrupt topology, `journal_s` and related JBD2 tags for ext4 journaling state, `kvm`, `kvm_vcpu`, `kvm_vcpu_arch`, `kvmppc_ops`, `kvmppc_xive*`, `machdep_calls`, `lppaca`, and `mmu_hash_ops` for PowerPC/KVM internals, `mm_struct` / `mm_walk_ops` / `mmu_notifier*` for address-space traversal and invalidation, `module` for loadable module metadata, `mddev` / `md_rdev` / `md_personality` for RAID personalities, `net`, `netns_ipv4`, `netns_ipv6`, `net_device`, `net_device_ops`, `netdev_rx_queue`, `netlink_sock`, `neigh_table`, `net_bridge*`, and `nf_conn` for core networking state. Dependency-wise, this chunk relies heavily on earlier declarations and kernel scalar types (`spinlock_t`, `atomic_t`, `__be*`, `list_head`, `callback_head`, `wait_queue_head_t`, etc.), with many forward declarations showing that only layout, not implementation, matters here.

Risks are all ABI/layout related. Many structs use bitfields, packed/flexible-array tails, anonymous unions/structs, endian-annotated integers, and cacheline padding placeholders (`long: 64;`), so any BPF consumer that assumes offsets manually is fragile; CO-RE relocations are the safe path. PowerPC-specific virtualization structs such as `kvm_vcpu_arch`, `kvm_arch`, `machine_check_event`, `lppaca`, and `mpic` are especially layout-sensitive and likely kernel-version dependent. Study notes: treat this file as a searchable schema catalog. For tracing work, start from top-level anchors (`net`, `net_device`, `mm_struct`, `kvm_vcpu`, `module`, `mddev`) and follow embedded pointers/ops tables to understand reachable state. Since this is only a chunk, conclusions should stay limited to visible field layouts and subsystem boundaries, not runtime logic.

### Chunk 8: `chunk-94cd19c5955f-00008-of-00012`

## `sources/bcc/libbpf-tools/powerpc/vmlinux.h`

**Purpose**
This chunk is part of a generated `vmlinux.h` for PowerPC, not hand-written kernel logic. It exposes kernel type layouts, enums, bitfields, flexible arrays, and ops tables so libbpf/BPF programs can compile against kernel data structures via BTF/CO-RE. The visible slice is a broad cross-section of kernel ABI surface rather than a cohesive module.

**Important symbols and configuration surface**
The chunk is dominated by subsystem data models and callback tables:
- Netfilter/networking: `nf_*`, `nh_*`, `packet_sock`, `proto`, `proto_ops`, `raw_sock`, `pingv6_ops`, `page_pool`, `rps_*`.
- NFS/RPC stack: `nfs_*`, `nfs4_*`, `rpc_*`, `rpc_clnt`, `rpc_xprt`, `rpc_task`, `rpc_procinfo`, `nfs_rpc_ops`, `nfs_server`, `nfs_client`, `nfs_inode`.
- Device/bus layers: `pci_*`, `platform_*`, `phy_*`, `pcmcia_*`, `pnp_*`, `nvdimm_*`, `nvmem_*`, `regmap_*`.
- Core kernel/runtime: `perf_*`, `proc_*`, `pid_namespace`, `request_queue`, `request`, `rcu_*`, `rq`, `zone`, `pglist_data`.
- PowerPC/arch-specific: `paca_struct`, `power_pmu`, `powerpc_jit_data`, `pci_controller`, `pnv_phb`, `opal_*`, `nx842_*`.

A recurring pattern is ops structs full of function pointers (`nfs_rpc_ops`, `rpc_xprt_ops`, `phy_driver`, `platform_driver`, `pci_driver`, `proto_ops`, `regmap_bus`). In `vmlinux.h` these matter as layout descriptions, not as callable APIs for BPF.

**Dependencies**
This header slice depends heavily on:
- Kernel scalar typedefs and endian types like `__u32`, `__be32`, `ktime_t`, `atomic_t`, `spinlock_t`.
- Extensive forward declarations (`struct net`, `struct sock`, `struct inode`, `struct rpc_clnt`, `struct pci_dev`, etc.).
- Kernel configuration and architecture choices that affect field presence, padding, cacheline alignment, bitfields, and flexible-array members.
- BTF generation from the target PowerPC kernel build; this file is only valid relative to that kernel’s type metadata.

**Integration role**
Within `bcc/libbpf-tools`, this file serves as the type-definition bridge between BPF source and live kernel memory. Tools include it to read fields from kernel objects such as:
- NFS/RPC request state and client/session metadata.
- Socket, packet, nexthop, and protocol internals.
- PCI/device/PHY state for tracing or observability.
- Scheduler, perf, memory-management, and RCU structures on PowerPC systems.

This chunk particularly supports observability across storage/network paths because it exposes end-to-end object graphs like `nfs_* -> rpc_* -> socket/xprt` and device/runtime graphs like `pci_*`, `platform_*`, `phy_*`.

**Risks**
- This is a partial chunk beginning mid-structure and ending truncated; do not assume completeness of any type shown here.
- Layouts are kernel-version- and config-sensitive. Even with CO-RE, fields may disappear, move, or change size.
- Many structs contain bitfields, anonymous unions, zero-length/flexible arrays, and alignment padding; these are easy places for incorrect field assumptions.
- Internal structs such as `rq`, `zone`, `perf_event`, `rpc_xprt`, `nfs_inode`, and `paca_struct` are especially unstable across kernels.
- Function-pointer tables are present for shape only; BPF programs should not treat them as stable interfaces.
- Arch-specific structures here (`paca_struct`, `pci_controller`, `powerpc_jit_data`, `pnv_phb`, `opal_*`) make this header unsuitable for non-PowerPC targets.

**Study notes**
- Treat the file as a generated ABI map, not implementation source.
- For research, group symbols by subsystem instead of reading linearly: NFS/RPC, networking, PCI/device model, perf/scheduler, MM/RCU, PowerPC arch.
- Prioritize fields a BPF tool actually dereferences; most of this surface area is incidental.
- When studying a trace path, follow object ownership chains visible here, e.g. `nfs_pgio_header -> rpc_task -> rpc_rqst -> rpc_xprt`, or `packet_sock -> packet_ring_buffer`, or `pci_dev -> pci_bus -> pci_host_bridge`.
- Any conclusions about behavior need corroboration from real kernel implementation files; this header only gives structure layout.

### Chunk 9: `chunk-94cd19c5955f-00009-of-00012`

## `sources/bcc/libbpf-tools/powerpc/vmlinux.h` (partial chunk)

This chunk is part of a generated `vmlinux.h` type dump for PowerPC kernels, not handwritten program logic. Its purpose is to expose kernel data-layout metadata to BPF/libbpf tooling so probes can read in-kernel objects by field name and offset. The chunk is especially dense with subsystem state structs rather than helper macros or functions.

Important visible symbols fall into several clusters:
- Scheduler/process state: `task_struct`, `thread_struct`, `thread_info`, `sched_class`, `sched_domain`, `sched_entity`, `signal_struct`, `sighand_struct`, `taskstats`, `task_group`. These are core for tracing task lifecycle, scheduling, CPU time, NUMA, and signal behavior.
- Networking: `rtable`, `rtnl_*`, `socket`, `sock_xprt`, `softnet_data`, `sk_buff`-adjacent structs, plus very large SCTP/TCP surfaces such as `sctp_association`, `sctp_chunk`, `sctp_transport`, `sctp_sock`, `tcp_sock`, `tcp_info`, `tcp_request_sock`, `tcphdr`. These provide protocol state layouts that BPF probes often inspect.
- Storage/block/filesystem: `rq_qos`, `rtc_device`, `scsi_*`, `sg_*`, `super_block`, `shmem_*`, `swap_info_struct`, `shrinker`. These cover queueing, SCSI command flow, scatter/gather I/O, VFS state, and memory-backed filesystems.
- Security/isolation: `seccomp_*`, `security_list_options`, `security_hook_list`, `selinux_*`, `sidtab`, `superblock_security_struct`, `task_security_struct`. This is the LSM/seccomp ABI surface relevant to security tracing.
- Tracing/instrumentation: `trace_array`, `trace_event_call`, `trace_event_class`, `trace_buffer`, and many `trace_event_data_offsets_*` structs. Those offset structs are generated metadata for tracepoint payload string/dynamic-field locations.
- PowerPC-specific ABI/kernel details: `sigcontext`, `rt_sigframe`, `systemcfg`, `thread_struct`, `rtas_*`, `smp_ops_t`, `slb_shadow`. These are architecture-specific and are likely the main reason this file lives under `powerpc/`.

Dependencies are entirely structural: nearly every type references other kernel core types (`list_head`, `rb_node`, `callback_head`, `spinlock_t`, `atomic_t`, `wait_queue_head_t`, `sock`, `sk_buff`, `net_device`, `inode`, `device`, `page`, `timer_list`). The file acts as a transitive type graph for kernel memory layout, with forward declarations used where full definitions are elsewhere in the generated header.

Integration role: for `bcc/libbpf-tools`, this header is the compile-time contract between BPF C programs and the running PowerPC kernel’s BTF-described layouts. The value is ABI shape, not behavior. Any tool reading `task_struct`, `tcp_sock`, `scsi_cmnd`, `super_block`, or `trace_event_call` fields depends on these exact definitions matching the target kernel.

Risks:
- Extremely version- and arch-sensitive. These layouts are not stable kernel UAPI.
- Heavy use of bitfields, flexible arrays, packed structs, and embedded unions (`sctp_*`, `tcp_*`, `trace_event_data_offsets_*`, `sg_io_v4`, `tpm_*`) makes naive field access brittle.
- This is only a partial chunk, so some referenced types/macros/enum meanings are outside view.
- Generated placeholders like repeated anonymous `long: 64;` padding indicate alignment-sensitive BTF output; they are useful for offsets but poor for human reasoning.

Study notes:
- Treat this as a lookup table, not source to modify.
- Start from anchor structs you actually need (`task_struct`, `tcp_sock`, `sctp_association`, `scsi_cmnd`, `super_block`, `trace_event_call`) and follow only directly referenced fields.
- For BPF work, prioritize fields that are likely read by probes and avoid depending on rarely-used tail fields or packed protocol payload structs unless necessary.

### Chunk 10: `chunk-94cd19c5955f-00010-of-00012`

## `sources/bcc/libbpf-tools/powerpc/vmlinux.h`

This chunk is an auto-generated kernel type mirror centered on tracing and ABI layout. The dominant content is `trace_event_data_offsets_*` metadata and `trace_event_raw_*` payload structs for hundreds of tracepoints, followed by core tracing/ftrace types (`trace_event_file`, `tracepoint`, `tracer`, `trace_probe_event`, `trace_kprobe`, `trace_uprobe`) and then ordinary kernel structs in the `t`-`v` range (`tty_*`, `uart_*`, `udp_*`, `unix_*`, `uprobe*`, `urb`/USB, `user_namespace`, `vas_*`, `vc_*`, `vdso_*`). Its purpose in a libbpf tool tree is to provide compile-time C layouts matching a specific PowerPC kernel BTF snapshot so BPF programs and user-space readers can access kernel fields safely by offset.

Important visible symbols:
- `trace_event_data_offsets_*` structs encode `__data_loc` string/blob offsets for tracepoint payloads; many are empty for fixed-layout events, while others expose named dynamic fields like `filename`, `cmnd`, `addr`, `name`, `program`.
- `trace_event_raw_*` structs are the actual tracepoint record layouts: fixed header `struct trace_entry ent`, concrete scalar fields, then `char __data[0]` flexible tails for variable data referenced by `__data_loc_*`.
- Core tracing infrastructure appears in `trace_event_fields`, `trace_event_functions`, `trace_event_file`, `trace_export`, `tracepoint`, `tracepoint_ext`, `tracer`, `tracer_flags`, `tracer_stat`, `trace_probe_event`, `trace_subsystem_dir`, `tracefs_fs_info`, and `tracefs_inode`.
- Subsystem-heavy event families in this slice include scheduler (`trace_event_raw_sched_*`), block I/O, ext4/jbd2, NFS/RPC/SVC/XPRT, XFS, DMA/IOMMU, networking/TCP/XDP, power/RTC, and memory management/vmscan/compaction.
- ABI-sensitive packed/flexible constructs are visible in USB descriptors, `update_props_workarea`, `usb_host_endpoint`, many `__attribute__((packed))` descriptor types, and multiple zero-length/flexible array tails.

Dependencies are broad and implicit: these layouts rely on types defined elsewhere in `vmlinux.h` such as `trace_entry`, `list_head`, `atomic_t`, `refcount_t`, `dev_t`, `ino_t`, `xfs_*`, `ext4_*`, `ktime_t`, `journal_t`, `sock`, `sk_buff`, `usb_device`, `device`, and PowerPC-specific types like `vdso_arch_data` and RTAS/VAS-related structs. Integration-wise, BCC/libbpf tools can cast raw tracepoint buffers to the matching `trace_event_raw_*` type, decode dynamic strings via the corresponding `trace_event_data_offsets_*`, and navigate tracing internals if probing ftrace/kprobe/uprobe state.

Risks and study notes:
- This is layout-only code; correctness depends entirely on kernel-version and architecture match. Any drift in BTF/kernel config can silently break offset assumptions.
- `__data_loc_*` fields are not direct pointers; readers must decode offset/length semantics from the trace record tail rather than dereference them.
- Many structs contain bitfields, explicit padding, `long: 64` anonymous holes, packed descriptors, or flexible arrays, all of which are easy to misread in BPF/C if copied manually.
- For study, treat this chunk as a schema catalog: first learn the generic tracepoint pattern (`trace_entry` + fixed fields + `__data_loc` + `__data[0]`), then examine subsystem-specific families such as `sched`, `ext4`, `rpc`, and `xfs`, which are richly represented here and likely important to libbpf tools.

### Chunk 11: `chunk-94cd19c5955f-00011-of-00012`

## `sources/bcc/libbpf-tools/powerpc/vmlinux.h`

This chunk is a partial view of a generated kernel type header for PowerPC, meant to expose Linux kernel BTF-derived layouts to `libbpf-tools`. Its purpose is ABI description, not business logic: it provides concrete C type layouts, function-pointer signatures, enums-in-struct fields, flexible-array members, and endianness-tagged on-disk/network structures so BPF programs and related tooling can compile against kernel object models.

Important visible symbol groups:
- Memory/VMA core: `vm_area_struct`, `vm_fault`, `vm_operations_struct`, `vm_special_mapping`, `vm_struct`, `vmap_area`, `vmap_block`, `vmap_node`, `writeback_control`, `wb_writeback_work`.
- Device/virt stack: `virtio_device`, `virtio_net_hdr`, `vio_dev`, `vio_driver`, `vga_device`, `vhost_task`.
- Network data path: VLAN types (`vlan_dev_priv`, `vlan_hdr`, `vlan_info`), XDP/AF_XDP types (`xdp_frame`, `xdp_buff_xsk`, `xdp_sock`, `xdp_umem`, `xsk_buff_pool`), XFRM/IPsec types (`xfrm_state`, `xfrm_policy`, `xfrm_mode_cbs`, `xfrm_type`, `xfrm_dst`).
- Workqueue/scheduler infra: `worker`, `worker_pool`, `workqueue_struct`, `wq_flusher`, `wq_node_nr_active`.
- Filesystem-heavy region: extensive XFS internal and on-disk structs such as `xfs_mount`, `xfs_inode`, `xfs_trans`, `xfs_log_item`, `xlog`, `xfs_btree_cur`, `xfs_dinode`, `xfs_sb`, `xfs_agf`, `xfs_agi`, `xfs_attr*`, `xfs_dir*`, quota/log intent items, and recovery metadata.

Dependencies and integration role:
- This header depends on many kernel primitive types being already defined or generated elsewhere in the same header: `spinlock_t`, `atomic_t`, `list_head`, `rb_node`, `net_device`, `page`, `task_struct`, `uuid_t`, `__be*`/`__le*`, etc.
- Function-pointer fields mirror kernel callback APIs, so tools can describe subsystem hooks without including live kernel headers.
- The visible XFS, XDP, XFRM, VLAN, VMA, and workqueue structs indicate this header supports tracing/probing across filesystem, memory-management, networking, and asynchronous execution paths.

Risks and ABI notes:
- The many `long: 64;` entries are anonymous bitfield/padding artifacts from BTF generation; they signal layout preservation and make manual reading/error-prone editing unsafe.
- Layout is architecture- and kernel-build-specific. PowerPC sizes, alignment, and field ordering can differ from x86 or from another kernel release.
- Packed/on-disk structs (`__attribute__((packed))`, `__be*`, `__le*`) are especially sensitive: `xfs_*`, `vfs_cap_data`, `virtio_net_hdr`, `xcede_latency_record` reflect serialized ABI rather than in-memory convenience types.
- Flexible arrays (`[0]`) and embedded callback tables mean consumers must avoid assuming object size from the visible prefix alone.
- Because this is only a chunk, any conclusions about completeness of a subsystem’s definitions should be avoided.

Study notes:
- Treat this file as generated schema for CO-RE/BTF-based access, not hand-maintained kernel source.
- For tracing work, start from high-value roots here: `vm_area_struct` for MM, `xdp_sock`/`xdp_frame` for packet path, `xfrm_state`/`xfrm_policy` for IPsec, `xfs_inode`/`xfs_mount`/`xlog` for XFS.
- When reading subsystem structs, separate “runtime control objects” (`xfs_mount`, `worker_pool`, `virtio_device`) from “wire/on-disk formats” (`xfs_dsb`, `xfs_dinode`, `virtio_net_hdr`, `xfrm_algo*` payload structs).

### Chunk 12: `chunk-94cd19c5955f-00012-of-00012`

## `sources/bcc/libbpf-tools/powerpc/vmlinux.h`

This chunk is the tail of an auto-generated kernel type header for PowerPC libbpf tools. Its purpose is not to implement behavior, but to mirror kernel-visible ABI/type information so BPF programs can compile against kernel structs, callback signatures, tracepoint prototypes, and kfunc declarations without including in-kernel headers directly.

Important visible symbols:
- Compression/memory structs: `struct xz_dec_bcj`, `struct xz_dec_lzma2`, `struct z_stream_s`, `struct zpool`, `struct zpool_driver`, `struct zs_pool`, `struct zspage`, `struct zswap_entry`, `struct zswap_pool`. These expose layout for BPF-side field access when those kernel types appear in tracing contexts.
- Large typedef families:
  - `btf_bpf_*`: BPF helper/kfunc-style callable signatures and typed helper interfaces.
  - `btf_trace_*`: typed tracepoint callback prototypes for many subsystems (`block`, `ext4`, `nfs`, `rpc`, `xfs`, scheduler, IRQ, memory management, networking).
  - Generic kernel callback typedefs like `task_work_func_t`, `syscall_fn`, `writepage_t`, `rpc_action`, `perf_irq_t`, etc.
- Forward declarations near the end (`struct bpf_iter`, `struct acpi_device`, `struct fscrypt_inode_info`, etc.) keep later prototypes valid without full definitions.
- BPF kfunc export block under `#ifndef BPF_NO_KFUNC_PROTOTYPES`: many `extern ... __weak __ksym` declarations such as `bpf_cpumask_*`, `bpf_dynptr_*`, `bpf_iter_*`, `bpf_task_*`, `bpf_wq_*`, and TCP congestion helpers like `cubictcp_*`, `tcp_reno_*`.
- Closing config/compat guards:
  - `#ifndef BPF_NO_KFUNC_PROTOTYPES`
  - `#ifndef BPF_NO_PRESERVE_ACCESS_INDEX`
  - header guard close `#endif /* __VMLINUX_H__ */`

Dependencies and integration role:
- Depends on earlier macro/type definitions in the same generated header (`__weak`, `__ksym`, `__bpf_fastcall`, integer typedefs, kernel structs, enums).
- Serves as a generated contract between libbpf/BPF source and a specific kernel BTF snapshot for the PowerPC target.
- The `btf_trace_*` typedef coverage is especially relevant for typed tracing/tracepoint attachment and BTF-assisted verification.
- The kfunc prototypes expose verifier-known callable kernel symbols; user BPF code can reference them symbolically, but availability still depends on runtime kernel support.

Risks:
- Strong kernel/version coupling: this file is architecture- and BTF-snapshot-specific, so stale regeneration can cause field/prototype mismatch or rejected BPF loads.
- Kfunc presence is not guaranteed just because a prototype exists here; verifier/runtime support can differ by kernel config/version.
- The header is extremely broad; compile cost and symbol noise are high, and accidental reliance on unstable/internal kernel types is easy.
- Because this is only the tail chunk, some referenced structs/macros/enums are defined earlier; conclusions about full coverage or exact generation settings should stay limited.

Study notes:
- Treat this as generated ABI metadata, not handwritten logic.
- `__weak __ksym` marks BPF-callable kernel symbols in a form consumable by libbpf/Clang.
- `BPF_NO_KFUNC_PROTOTYPES` disables this callable symbol surface if a build wants only struct layouts.
- `BPF_NO_PRESERVE_ACCESS_INDEX` closing pragma indicates the file participates in CO-RE field relocation support earlier in the header.
- For research, the most useful grouping here is: typed tracepoint signatures, generic callback typedefs, and the final kfunc export catalog.
