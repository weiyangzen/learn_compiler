# Research: sources/bcc/libbpf-tools/s390/vmlinux.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bcc/libbpf-tools/s390/vmlinux.h`
Chunk count: 10

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bcc/libbpf-tools/s390/vmlinux.h/chunk-4e3b50ea2ea0-00001-of-00010_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bcc/libbpf-tools/s390/vmlinux.h/chunk-4e3b50ea2ea0-00002-of-00010_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bcc/libbpf-tools/s390/vmlinux.h/chunk-4e3b50ea2ea0-00003-of-00010_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bcc/libbpf-tools/s390/vmlinux.h/chunk-4e3b50ea2ea0-00004-of-00010_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bcc/libbpf-tools/s390/vmlinux.h/chunk-4e3b50ea2ea0-00005-of-00010_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bcc/libbpf-tools/s390/vmlinux.h/chunk-4e3b50ea2ea0-00006-of-00010_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bcc/libbpf-tools/s390/vmlinux.h/chunk-4e3b50ea2ea0-00007-of-00010_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bcc/libbpf-tools/s390/vmlinux.h/chunk-4e3b50ea2ea0-00008-of-00010_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bcc/libbpf-tools/s390/vmlinux.h/chunk-4e3b50ea2ea0-00009-of-00010_research.md` |
| 10 | 2359296-2489938 | `Docs/researches/chunks/sources/bcc/libbpf-tools/s390/vmlinux.h/chunk-4e3b50ea2ea0-00010-of-00010_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-4e3b50ea2ea0-00001-of-00010`

## `sources/bcc/libbpf-tools/s390/vmlinux.h`

This chunk is an s390-specific `vmlinux.h` header used as a kernel ABI mirror for BPF/libbpf tooling. The top of the file sets up BPF/Clang compilation helpers: `__VMLINUX_H__` include guard, `preserve_access_index` via `#pragma clang attribute push`, and helper attributes/macros `__ksym`, `__weak`, and `__bpf_fastcall`. After that, the file is almost entirely generated constant surface: thousands of `enum` and `typedef enum` definitions that expose kernel/UAPI/internal symbolic values to BPF programs and companion userspace code.

Important visible symbol groups:
- BPF core surface: `bpf_cmd`, `bpf_map_type`, `bpf_prog_type`, `bpf_attach_type`, `bpf_func_id`, `bpf_link_type`, `bpf_reg_type`, `bpf_return_type`, many `BPF_F_*` flag enums, ring buffer constants, verifier-related register/type enums, and CO-RE relocation kinds like `bpf_core_relo_kind`.
- Net/kernel UAPI constants: large netlink/route/devlink/ethtool namespaces such as `RTM_*`, `IFLA_*`, `NDA_*`, `DEVLINK_*`, `ETHTOOL_*`, `XFRM_*`, `TCP_*`, `UDP_*`, `IPPROTO_*`.
- Filesystem/block/tracing/kernel internals: `BTRFS_*`, `EXT4_*`, `FTRACE_*`, `TRACE_EVENT_*`, `BLK_*`, `REQ_F_*`, `QUEUE_FLAG_*`, `SB_*`, quota and scheduler enums.
- s390-specific material: `HWCAP_NR_*`, `INSTR_*`, `LONG_INSN_*`, `S390_CPU_FEATURE_*`, `PSW_BITS_*`, `arch_id`, `cpuhp_state` entries with s390 hooks, and device/channel related enums.
- Compression/crypto parser state copied into typedef enums: `ZSTD_*`, `BIT_DStream_status`, `inflate_mode`, `block_state`, `FSE_repeat`, `HUF_repeat`, `ZSTD_strategy`, etc.

Dependencies and configuration visible in the chunk:
- Requires Clang features for `__has_attribute` and `preserve_access_index`; this strongly suggests CO-RE-style field access preservation.
- No `#include`s appear in this chunk; it is intended to be self-contained as a generated type/constants header.
- The file depends on kernel BTF/kernel headers at generation time, even though that generation step is not shown here.

Integration role:
- Serves as the constant/type vocabulary layer between `libbpf-tools` code and the target s390 kernel ABI.
- Because the path is `bcc/libbpf-tools/s390/vmlinux.h`, this header is architecture-scoped; tools built against it can use kernel enum values without pulling live kernel headers at compile time.
- The mix of UAPI and internal enums suggests consumers may include both userspace control-plane code and BPF-side programs that need exact numeric values.

Risks:
- This looks generated and very drift-prone: if it does not match the target kernel’s BTF/UAPI, BPF CO-RE assumptions or enum values can silently diverge.
- The namespace is extremely broad and polluting. Generic identifiers like `false`, `true`, `Opt_*`, `REGISTER`, `INDEX`, `DONE`, `UNUSED`, etc. can collide with project code or system headers.
- Being architecture-specific, values and available enums may differ from non-s390 `vmlinux.h` variants.
- This chunk is only a partial view; many likely-important structs are not visible here, so using it for field-layout research alone would be incomplete.

Study notes:
- Treat this as generated ABI data, not hand-maintained logic.
- For research, navigate by subsystem prefix (`BPF_`, `IFLA_`, `DEVLINK_`, `BTRFS_`, `EXT4_`, `TRACE_`, `S390_`) rather than reading linearly.
- The first few macros are the most semantically important part of the header design; the rest is primarily numeric compatibility surface.

### Chunk 2: `chunk-4e3b50ea2ea0-00002-of-00010`

## `sources/bcc/libbpf-tools/s390/vmlinux.h`

Purpose: this chunk is part of a generated `vmlinux.h` for s390, exposing Linux kernel BTF-derived enums, typedefs, and struct layouts to libbpf/BPF-side C code. It is not algorithmic application logic; its value is ABI shape and constant fidelity.

Important symbols/configuration:
- Large enum surface for kernel UAPI and internal constants across networking, block, tracing, memory, filesystems, RDMA, TPM, io_uring, perf, and s390-specific subsystems.
- s390/arch-relevant pieces are especially prominent:
  - `enum perf_event_s390_regs`, `struct pt_regs`, `user_pt_regs`, `s390_regs`, `s390_fp_regs`, `_sigregs`, `_sigregs_ext`
  - qeth/qdio/diag/ipl/zpci enums and DASD/ECKD/FBA structs such as `dasd_diag_*`, `PFX_eckd_data`, `LRE_eckd_data`, `DE_eckd_data`
- BPF integration anchors:
  - `typedef user_pt_regs bpf_user_pt_regs_t`
  - BPF-related enums such as `execmem_type`, `kfunc_ptr_arg_type`, `special_kfunc_type`, `netns_bpf_attach_type`, `xdp_action`
  - packet/context structs like `struct __sk_buff` begin here
- Kernel scalar/type aliases are defined in bulk: `__u*`, `__s*`, `u8/u16/u32/u64`, `pid_t`, `size_t`, `ktime_t`, `dma_addr_t`, `xfs_*`, etc.
- Complex subsystem layout declarations appear for:
  - traffic control: `struct Qdisc`, `Qdisc_ops`, `Qdisc_class_ops`
  - block/scsi: `blk_mq_tag_set`, `Scsi_Host`
  - device core: `struct device`, `dev_pm_info`, `dev_links_info`
  - compression internals: HUF/FSE/LZ4/ZSTD state structs (`ZSTD_CCtx`, `ZSTD_DCtx`, `ZSTD_matchState_t`, etc.)

Dependencies:
- Depends on kernel BTF/layout generation rather than normal hand-authored headers.
- Many declarations reference forward-declared kernel structs (`buffer_head`, `folio`, `task_struct`, `net_device`, `module`, `pmu`, `cgroup`, etc.), so consumers can compile against shapes without full definitions.
- Compression-related structs imply kernel inclusion of bundled codec internals; this matters for BTF completeness, not because libbpf-tools necessarily use them directly.

Integration role:
- Serves as the architecture-specific contract between BPF programs/libbpf tooling and the running kernel on s390.
- Enables CO-RE-style field/enum access by mirroring kernel type layouts and constants in userspace-visible C.
- The breadth of included subsystems means one generated header can support probes touching networking, block IO, scheduling, tracing, TPM/security, and arch registers without separately importing many kernel headers.

Risks:
- Extremely version-sensitive: enum values and struct layouts must match the kernel that produced the header.
- Internal kernel structs are present alongside UAPI-like constants; relying on unstable internal fields can break across kernel revisions even if compilation succeeds.
- Architecture specificity is high. Types like `pt_regs`, perf register enums, qeth/qdio/DASD layouts, and some bit widths are s390-specific and not portable.
- Generated headers this large are noisy; it is easy to couple a probe to incidental/internal fields instead of stable tracepoint arguments or helper-visible context.

Study notes:
- Read this as an ABI catalog, not business logic.
- For BPF work, focus first on:
  - register/context structs (`pt_regs`, `bpf_user_pt_regs_t`)
  - packet/context types (`__sk_buff`, XDP-related enums)
  - subsystem structs actually touched by the target probe
- Treat huge enum blocks as authoritative numeric mappings for event/action/state decoding.
- When reviewing tool code that includes this file, check whether it uses stable tracepoint data or raw internal structs; that distinction is the main maintainability signal in this chunk.

### Chunk 3: `chunk-4e3b50ea2ea0-00003-of-00010`

## `sources/bcc/libbpf-tools/s390/vmlinux.h`

This chunk is a generated kernel type header, not handwritten logic. Its purpose is to expose the exact s390 kernel data layouts needed by BPF/libbpf tooling, especially for CO-RE field access and verifier-visible context types. The visible region is dominated by kernel ABI/type descriptions for BPF internals, networking, block I/O, crypto, audit, and Btrfs.

Important symbols in this slice:
- BPF UAPI and runtime: `union bpf_attr`, `struct bpf_map`, `bpf_map_ops`, `bpf_prog`, `bpf_prog_aux`, `bpf_link`, `bpf_link_ops`, `bpf_verifier_env`, `bpf_verifier_state`, `bpf_reg_state`, `bpf_ctx_convert`, `bpf_ringbuf`, `bpf_htab`, `bpf_array`, `bpf_dtab`, `bpf_local_storage_map`, `bpf_struct_ops_map`, `bpf_trampoline`, `bpf_iter_*`, `btf`, `btf_type`, `btf_record`.
- BPF program context/kernel bridge types: `sk_buff`, `xdp_md`, `xdp_buff`, `bpf_sock`, `bpf_sock_addr`, `bpf_sock_ops`, `sk_msg_md`, `bpf_flow_keys`, `bpf_perf_event_data`, `bpf_sysctl`, `bpf_sockopt`, `bpf_sk_lookup`.
- Core kernel objects commonly traced from BPF: `file`, `inode`, `address_space`, `bio`, `sock`, `sock_common`, `scatterlist`, `iov_iter`.
- Block layer and storage: `bio`, `bio_set`, `blk_mq_*`, `block_device`, `backing_dev_info`, `blk_crypto_*`.
- Filesystem-heavy region: extensive `btrfs_*` on-disk, ioctl, transaction, extent, block-group, root, inode, and workqueue structs.
- s390/arch-specific types visible here: `arch_uprobe`, `arch_vdso_time_data`, `ap_card`, `ap_queue`, `airq_*`, `iucv_message`, plus s390 crypto/AP bus data.

Dependencies and integration role:
- Depends on kernel BTF/type extraction matching one specific s390 kernel build.
- Consumed at compile time by libbpf/BCC-style programs that need stable field names while letting CO-RE relocate offsets.
- The `bpf_ctx_convert`, `bpf_verifier_*`, and `btf_*` families are especially important for tools that inspect or attach to many BPF program types.

Risks:
- Extremely version-sensitive: offsets, bitfields, unions, and even field existence can change across kernels.
- Architecture-specific: this `s390` header should not be treated as portable to x86/arm.
- Packed structs and bitfields (`__attribute__((packed))`, many flag bitfields) are easy to misuse if code assumes natural alignment.
- This is a partial chunk only; relationships are visible, but not the surrounding typedefs/macros/enums that may be required to interpret some fields precisely.

Study notes:
- If the research target is BPF, focus first on `union bpf_attr`, `bpf_map`/`bpf_prog`/`bpf_link`, `bpf_verifier_env`, and `btf*`; they define the user/kernel API, object model, verifier state machine, and CO-RE metadata surface.
- If the target is storage tracing, the useful anchors are `bio`, `blk_mq_*`, `block_device`, and the large `btrfs_*` cluster.
- Because this file is generated layout metadata, the main value is understanding field names, nesting, and subsystem boundaries, not control flow.

### Chunk 4: `chunk-4e3b50ea2ea0-00004-of-00010`

## `sources/bcc/libbpf-tools/s390/vmlinux.h`

**Purpose.** This chunk is part of an auto-generated `vmlinux.h` for s390, exposing kernel type layouts to libbpf/BPF programs without including kernel headers. It is ABI-description code, not logic: the value is in exact struct/union/bitfield shape.

**Important symbols/configuration.** The dominant subsystem here is s390 channel I/O and storage:
`ccw_device`, `ccw_device_private`, `ccw_driver`, `ccw_request`, `irb`, `scsw`, `senseid`, `pgid`, `channel_path*`, `channel_subsystem`, many `chsc_*` request/response layouts, and DASD types such as `dasd_device`, `dasd_block`, `dasd_ccw_req`, `dasd_discipline`, `dasd_eckd_*`, `dasd_fba_*`, `dasd_profile_info`. These are packed, bitfield-heavy, and often model hardware command blocks or firmware replies. The chunk also includes many generic kernel ABI surfaces: cgroup/cpuset/cpufreq/cpuidle/scheduler structs, crypto API structs, DMA/DM/devlink/ethtool objects, console/debugfs/eventpoll, and ext4 on-disk / in-memory metadata (`ext4_super_block`, `ext4_inode`, `ext4_inode_info`, `ext4_sb_info`, fast-commit structs).

**Dependencies.** Most types depend on kernel-wide typedefs and forward declarations (`struct device`, `struct work_struct`, `struct net_device`, `struct inode`, `struct super_block`, `struct task_struct`, `dma32_t`, `dma64_t`, `atomic_t`, `spinlock_t`, `wait_queue_head_t`, etc.). Many visible fields are pointers to opaque types, so this header is primarily for layout compatibility rather than standalone compilation logic.

**Integration role.** In libbpf-tools, `vmlinux.h` is the bridge between BPF C code and the running kernel’s BTF-described types. For s390 tools, the visible CCW/CHSC/DASD definitions are especially relevant for tracing I/O paths, subchannel/channel events, device state, and IBM mainframe storage behavior. The generic kernel structs broaden what BPF probes can safely read across filesystem, scheduler, networking, crypto, and device-management paths.

**Risks.** The main risk is kernel-version and architecture drift: these layouts are exact snapshots, so field offsets, bitfield packing, flexible-array members, and `__attribute__((packed))` objects are highly fragile across kernel updates. s390 hardware-facing structs are especially sensitive to endianness and bit ordering. Large “kitchen sink” inclusion also raises accidental misuse risk: many structs here are partial views with opaque members or padding-only regions, and several flexible-array tails (`[0]`) require care in BPF reads.

**Study notes.** Read this chunk as an ABI catalog, not source behavior. Group it mentally into: `ccw/chsc/channel` transport, `dasd` block storage, generic kernel resource/control structs, and ext4 metadata. For BPF research, prioritize stable anchor structs with recognizable ownership links (`ccw_device -> private`, `dasd_device -> cdev/block/discipline`, `ext4_inode_info -> vfs_inode`, `devlink -> ops/dev`). Ignore large padding runs and anonymous reserved bitfields except when exact hardware layout matters.

### Chunk 5: `chunk-4e3b50ea2ea0-00005-of-00010`

## `sources/bcc/libbpf-tools/s390/vmlinux.h`

**Purpose**  
This chunk is auto-generated kernel type metadata, not handwritten logic. It provides a large slice of `struct`/`union`/typedef definitions for the s390 kernel ABI surface that libbpf-based tools can compile against, especially for CO-RE/BTF-driven field access. The content is schema-like: filesystem, tracing, networking, io_uring, FUSE, RDMA, IOMMU, memory-management, and device-model types.

**Important symbols / configuration**  
Notable clusters visible here:
- Filesystems and VFS: `ext4_*`, `fanotify_*`, `fsnotify_*`, `file_operations`, `inode_operations`, `fs_context`, `fs_parameter_spec`, `fscrypt_*`, `fsverity_*`, `fuse_*`, `iomap_*`.
- Tracing / observability: `ftrace_*`, `fgraph_*`, `trace_iterator`, `hist_*`, `fetch_insn`, `fetch_type`.
- Networking / routing: `fib_*`, `fib6_*`, `flow_*`, `flowi*`, `ip*`, `ipv6*`, `icmp*`, `inet_*`, `ip_tunnel*`.
- Async I/O: dense `io_uring` surface including `io_ring_ctx`, `io_kiocb`, `io_uring_sqe`, `io_uring_params`, `io_wq*`.
- RDMA / IB: `ib_device_ops`, `ib_device`, `ib_qp`, `ib_cq`, `ib_mr`, `ib_flow*`, `rdma_ah_attr`.
- Memory / IOMMU / page cache: `page`, `folio`, `folio_iter`, `iommu_*`, `iova_*`, `hmm_range`, `hugetlb*`.

Layout-relevant patterns:
- Endianness-tagged fields: `__le16/__le32/__le64`, `__be16/__be32/__be64`.
- ABI-sensitive attributes: `__attribute__((packed))`.
- Flexible/zero-length trailing arrays: `foo[0]`, common in kernel UAPI-like payload structs.
- Bitfields used heavily in headers and control structs, e.g. `fanotify_event`, `icmpv6_nd_ra`, `io_ring_ctx`, `ib_port_attr`.

**Dependencies**  
This header depends on many earlier primitive definitions and forward declarations being present elsewhere in `vmlinux.h`: kernel integer typedefs, `list_head`, `rb_node`, `hlist_node`, `callback_head`, `spinlock_t`, `mutex`, `work_struct`, `net_device`, `inode`, `file`, `sk_buff`, `task_struct`, and many subsystem enums. In this chunk, many cross-subsystem references remain as pointers, showing it is a global kernel type graph rather than module-local code.

**Integration role**  
Within `libbpf-tools`, this file acts as a target-kernel type snapshot for s390. BPF programs and supporting user-space code can include it to resolve field offsets and nested layouts when accessing kernel objects. It is especially important for:
- BPF tracing of VFS, networking, scheduler, or io_uring internals.
- CO-RE relocations that need exact member names/layouts.
- Architecture-specific correctness for s390 builds.

**Risks**  
- Version skew: generated `vmlinux.h` must match the target kernel/BTF closely enough; old snapshots can silently break field access.
- Layout sensitivity: packed structs, bitfields, flexible arrays, and arch-specific alignment make manual assumptions dangerous.
- Subsystem churn: types like `io_ring_ctx`, `fib6_info`, `ib_device_ops`, and `fuse_conn` are large and kernel-internal, so fields are not stable APIs.
- Partial-view limitation: this chunk contains definitions only; behavioral meaning of flags/function pointers must be confirmed from implementation sites, not guessed here.

**Study notes**  
Read this chunk as an ABI/type index, not as executable code. For research, group it by subsystem and follow “root” structs first:
- VFS/filesystem entry points: `file_operations`, `inode_operations`, `fs_context`, `fuse_conn`.
- Network path objects: `flowi*`, `fib_*`, `fib6_*`, `inet_sock`, `ipv6_pinfo`.
- Async I/O core: `io_uring_sqe` -> `io_kiocb` -> `io_ring_ctx`.
- RDMA provider boundary: `ib_device_ops` and the resource structs it manages.

The highest-value takeaway from this chunk is the breadth of kernel-internal ABI exposure available to libbpf tools on s390, not any single algorithm.

### Chunk 6: `chunk-4e3b50ea2ea0-00006-of-00010`

## `sources/bcc/libbpf-tools/s390/vmlinux.h`

This chunk is a generated kernel type/layout header slice for `s390`, not hand-written logic. It exposes C struct/union/type definitions that BPF-side code can compile against, so its main purpose is ABI shape capture rather than behavior. The visible span is especially dense in kernel-internal data structures for interrupts, filesystems, journaling, s390 virtualization, memory management, modules, and networking.

Important symbols in this slice are the large “anchor” structs that other code tends to navigate from: IRQ core (`irq_chip`, `irq_desc`, `irq_domain`, `irqaction`, `msi_desc`, `msi_domain_info`), filesystem/storage (`iso_*`, `jbd2_*`, `journal_s`, `mddev`, `md_rdev`, `mapped_device`), s390-specific platform/virt state (`lowcore`, `kvm`, `kvm_vcpu`, `kvm_run`, `kvm_s390_sie_block`, `kvm_arch`, `iucv_*`), core MM (`mm_struct`, `mm_walk`, `mmu_notifier*`, `mem_cgroup*`, `lruvec`), module/livepatch/tracing (`module`, `kernel_param*`, `kprobe`, `kretprobe`, `klp_*`), and networking (`net`, `net_device`, `net_device_ops`, `netns_ipv4`, `netns_ipv6`, `neigh*`, `netlink_*`, `nf_conn*`, `mptcp_*`, `net_bridge*`). The header also preserves layout-sensitive details such as anonymous unions, packed structs, bitfields, flexible/zero-length arrays, and explicit padding/reserved slots; those are ABI-relevant even when semantically opaque.

Dependencies are entirely on kernel-internal types visible or forward-declared here: generic kernel primitives (`spinlock_t`, `mutex`, `list_head`, `rb_root`, `xarray`, `atomic_t`, wait queues, timers), many subsystem-private forward declarations (`task_struct`, `inode`, `sock`, `device`, `sk_buff`, `module`, `super_block`), plus s390-only machine types (`psw_t`, `ctlreg`, `__vector128`, lowcore/KVM-SIE structs). Integration-wise, this file is the type dictionary a libbpf-based tool would include to read kernel memory safely on s390; the networking and KVM sections are especially likely to support tracing tools that inspect live kernel objects by field offset.

Main risks are layout fragility and overreach. Many structs here are kernel-version-specific and architecture-specific, especially `lowcore`, `kvm_s390_*`, `module`, `mm_struct`, `net_device`, and `net`. Bitfields and packed structs can be compiler/layout sensitive; zero-length arrays (`foo[0]`) and trailing flexible storage require careful bounds handling; many fields are internal counters/locks rather than stable interfaces. For study, treat this chunk as a map of reachable object graphs, not an API: start from stable top-level objects (`task_struct` via `mm_struct`, `net_device`, `kvm`, `module`, `mddev`) and then follow only the fields a probe actually needs. Also note the chunk ends mid-definition at `packet_ring_buffer`, so the final type in this excerpt is incomplete.

### Chunk 7: `chunk-4e3b50ea2ea0-00007-of-00010`

## `sources/bcc/libbpf-tools/s390/vmlinux.h` (partial chunk)

**Purpose:** This is a generated `vmlinux.h` fragment for `s390`, exposing kernel BTF-derived type layouts to libbpf/BPF-side code. In this chunk there is no executable logic; the value is ABI shape: struct fields, unions, bitfields, callback signatures, packed wire/control blocks, and cacheline/padding placement.

**Important symbols and configuration visible here:**
- Networking and packet path: `packet_sock`, `packet_ring_buffer`, `page_pool`, `ptr_ring`, `sk_buff`-adjacent helpers, `proto`, `proto_ops`, `raw_sock`, `raw6_sock`, `sctp_*`, `rtnl_*`, `rps_*`.
- Device / bus / driver core: `pci_bus`, `pci_dev`, `pci_driver`, `pci_host_bridge`, `platform_device`, `platform_driver`, `phy_device`, `phy_driver`, `pmu`, `rtc_device`.
- Storage / block / SCSI: `request`, `request_queue`, `rq_qos*`, `scsi_cmnd`, `scsi_device`, `scsi_disk`, `scsi_host_template`, `sg_*`.
- Perf / tracing / BPF-adjacent: `perf_event_attr`, `perf_event`, `perf_buffer`, `perf_event_mmap_page`, `ring_buffer_per_cpu`, `rchan*`, `reuseport_array`, `prog_test_ref_kfunc`.
- Memory / scheduler / RCU: `zone`, `pglist_data`, `scan_control`, `sched_class`, `sched_entity`, `rq`, `root_domain`, `rcu_state`, `rcu_node`, `rcu_data`.
- s390-specific and IBM I/O: `pai*`, `qdio_*`, `qeth_*`, `runtime_instr_cb`, `sclp_*`, `s390_*`, `schib`, `pmcw`, `read_info_sccb`, `read_storage_sccb`.
- Security / SELinux / seccomp: `policydb`, `security_hook_list`, `seccomp_*`, `selinux_*`, `sidtab*`.
- Crypto / keying / signatures: `pkcs7_*`, `public_key*`, `rsa_*`, `shash_*`, `sig_alg`.
- ABI-sensitive annotations: many `__attribute__((packed))`, anonymous unions/structs, flexible arrays (`[0]` style), and dense bitfields.

**Dependencies and integration role:**
- Depends on kernel base types and subsystem enums defined elsewhere in the generated header: `struct sock`, `struct device`, `struct net_device`, `struct sk_buff`, `spinlock_t`, `atomic_t`, `refcount_t`, `enum ...`, etc.
- Serves as the type dictionary used by BPF programs and libbpf CO-RE relocations. The chunk is especially relevant for tools touching packet sockets, perf events, qeth/qdio on s390, scheduler state, storage, or security hooks.
- The heavy presence of driver callback tables (`*_ops`, `*_driver`, `*_class_ops`) shows this header is also a map of kernel extension points, not just data holders.

**Risks / caveats:**
- This file is kernel-version- and arch-specific. Field order, bitfields, padding, and even type presence can drift between kernels.
- `s390` layout matters: packed SCCB/QDIO/control structures and bitfield-heavy registers are particularly fragile if copied into handwritten code or assumed portable.
- Large amounts of `long: 64` padding and cacheline grouping indicate alignment-sensitive layouts; direct field-offset assumptions are risky.
- Flexible arrays and anonymous unions require careful BPF access patterns; some members may exist only conditionally in other kernels.
- This chunk is incomplete, so any interpretation of subsystem usage must stop at layout/ABI, not behavior.

**Study notes:**
- Treat this file as generated ABI metadata, not maintainable source.
- If researching a specific BPF tool, use this chunk to confirm exact field names/types for CO-RE reads, especially around `perf_event`, `page_pool`, `packet_sock`, `request_queue`, `qdio_irq`, `qeth_card`, and `scsi_*`.
- For s390-focused work, the `qdio_*`, `qeth_*`, `sclp_*`, `runtime_instr_cb`, and `read_*_sccb` families are the most architecture-distinct parts of this slice.
- For verifier/relocation safety, prefer stable top-level fields over nested packed bitfields unless the consuming code clearly requires them.

### Chunk 8: `chunk-4e3b50ea2ea0-00008-of-00010`

## `sources/bcc/libbpf-tools/s390/vmlinux.h` (chunk)

**Purpose**
This chunk is a partial type dump for the s390 kernel ABI surface exposed to BPF/libbpf tooling. It is almost entirely `struct`/`union`/typedef layout data, not executable logic. The visible span covers major kernel domains: signals and tasks, sockets/network stack, storage/filesystem, device-mapper, timing, TPM/TLS, and a very large tracing/tracepoint schema block.

**Important symbols and configuration**
- Process/signal state: `signal_struct`, `sighand_struct`, `sigpending`, `sigframe`, `task_struct`, `thread_struct`, `thread_info`, `taskstats`.
- Socket/networking core: `socket`, `socket_wq`, `sock_*` helpers, `sk_buff` satellites like `skb_shared_info`, `skb_frag`, `sk_psock`, `softnet_data`.
- TCP/TLS: `tcp_sock`, `tcp6_sock`, `tcp_info`, `tcp_md5sig_key`, `tcp_ao_key`, `tls_context`, `tls_sw_context_rx`, `tls_sw_context_tx`, TLS crypto info structs.
- Filesystem/storage: `super_block`, `super_operations`, `swap_info_struct`, `swap_extent`, `squashfs_super_block`, `stripe_c`, `target_type`.
- Timing/core kernel: `timekeeper`, `tk_data`, `timer_base`, `timerfd_ctx`, `tick_sched`, `tmigr_*`.
- TPM/security: `tpm_chip`, `tpm_class_ops`, `tpm2_auth`, `tpm_header`, `superblock_security_struct`, `task_security_struct`.
- Tracing ABI: `trace_event*`, `trace_array`, `trace_buffer`, `trace_event_file`, then hundreds of `trace_event_data_offsets_*` and `trace_event_raw_*` structs for concrete tracepoint payloads.
- ABI-shaping details are explicit throughout: `__attribute__((packed))`, bitfields, flexible/zero-length arrays (`char data[0]`, `sig[0]`, `frags[17]`), endianness-tagged integers (`__be16`, `__le32`).

**Dependencies**
- The file depends on earlier declarations/types not shown in this chunk: `struct sock`, `struct sk_buff`, `struct inode`, `spinlock_t`, `ktime_t`, `atomic_t`, `list_head`, `rb_node`, `uuid_t`, etc.
- The visible structs are tightly coupled to kernel subsystems and arch-specific types, especially s390-specific items like `subchannel`, `schib`, `tpi_info`, `irb`, `orb`, `sysinfo_*`, `stp_*`, and `trace_event_raw_s390_*`.

**Integration role**
- This header’s job is to give BPF-side C code exact kernel type layouts so probes can read fields from live kernel objects and tracepoint payloads.
- The large tracepoint block is especially relevant for libbpf tools: `trace_event_raw_*` payload structs map directly to event records, while `trace_event_data_offsets_*` describe variable-length string/blob fields via `__data_loc_*` members.
- The presence of deep networking (`tcp_sock`, `skb_*`, `softnet_data`), scheduler/task (`task_struct`), and filesystem (`super_block`, ext4/btrfs/xfs trace payloads) coverage suggests this chunk supports many observability tools from one shared ABI header.

**Risks**
- Kernel-version fragility: these layouts are ABI-sensitive; field order, padding, bitfields, and array sizes must match the target kernel exactly.
- Arch specificity: this is clearly the s390 variant, so reusing it on another architecture would be unsafe.
- Flexible-array and `__data_loc_*` fields are easy to misread; they are not inline strings but offsets into event payload storage.
- Packed structs and bitfields (`signature_*`, `tcphdr`, `stp_*`, `teid`, many trace structs) can break naive access code.
- This is only a chunk, so many referenced definitions and any surrounding macros/helpers are outside view.

**Study notes**
- Read it as a schema file, not hand-written business logic.
- For tracing work, focus on the pairing:
  - `trace_event_data_offsets_*` tells you which dynamic fields exist.
  - `trace_event_raw_*` gives the fixed payload layout plus `__data_loc_*` handles.
- For network probes, the most important visible anchors are `task_struct`, `socket`/`sock` satellites, `skb_shared_info`, `tcp_sock`, and TLS structs.
- For filesystem probes, `super_block` plus ext4/btrfs/xfs trace payload structs are the key entry points.
- s390-specific observability work should pay attention to `subchannel`, `sysinfo_*`, `stp_*`, and `trace_event_raw_s390_*`, since those are architecture-unique surfaces in this chunk.

### Chunk 9: `chunk-4e3b50ea2ea0-00009-of-00010`

## `sources/bcc/libbpf-tools/s390/vmlinux.h`

Purpose: this chunk is a generated kernel type/header dump, not handwritten algorithmic code. It exposes large portions of the Linux kernel ABI and data-model needed by consumers that include `vmlinux.h`, especially layout-sensitive code. The visible region is dominated by tracepoint payload structs, kernel subsystem object layouts, and XFS on-disk/in-memory metadata.

Important symbols/configuration:
- `trace_event_raw_xfs_*` structs define tracepoint payload layouts for many XFS events: allocation, btree ops, attrs, reflink/exchange, logging, quota, iomap, inode lifecycle, shutdown, fsmap, etc. These are layout contracts for tracing, not behavior.
- Generic tracing infrastructure appears via `tracepoint`, `trace_probe_event`, `trace_kprobe`, `trace_uprobe`, `tracer`, `tracer_flags`, `trace_array`-adjacent helper structs, `tracing_map*`, and many `btf_trace_*` / `btf_bpf_*` function typedefs. This indicates the file is intended to support BPF/tracing-facing type access across raw tracepoints, kprobes/uprobes, and BTF helpers.
- A very large XFS surface is present:
  - On-disk metadata/layout structs: `xfs_dsb`, `xfs_sb`, `xfs_agf`, `xfs_agi`, `xfs_agfl`, `xfs_dinode`, `xfs_dir*`, `xfs_attr*`, `xfs_disk_dquot`, `xlog_rec_header`.
  - In-memory runtime state: `xfs_mount`, `xfs_inode`, `xfs_trans`, `xfs_log_item`, `xlog`, `xfs_cil`, `xfs_perag`, `xfs_group`, `xfs_buf`, `xfs_btree_cur`, `xfs_da_args`, `xfs_defer_pending`, `xfs_dquot`, `xfs_rtgroup`.
  - Intent/done log items for deferred ops: `xfs_bui/bud`, `xfs_cui/cud`, `xfs_rui/rud`, `xfs_xmi/xmd`, `xfs_attri/attrd`, `xfs_efi/efd`.
- Other subsystem ABI blocks are also visible and may matter to tools reusing this header: `virtio_*`, `vring_*`, `udp_*`, `unix_sock`, `tty_*`, `vm_area_struct`, `userfaultfd_*`, `xdp_*`, `xsk_*`, `xfrm_*`, `zpci_*`, compression structs (`xz_*`, `zstd_*`, `zram_*`, `zswap_*`).

Dependencies and integration role:
- This file depends on exact kernel type definitions and configuration-selected fields/enums from the target s390 kernel build. Many structs reference other kernel types only by declaration (`struct xfs_mount`, `struct xfs_trans`, `struct bpf_map`, etc.), so inclusion order and matching companion definitions matter.
- Layout-sensitive details are explicit: `__be*`/`__le*` endianness annotations, packed structs, bitfields, zero-length/flexible arrays, and arch-specific padding holes. Those are critical for binary compatibility.
- XFS tracing structs integrate tracepoint data with the XFS runtime structs declared later in the chunk; the same header therefore supports both event decoding and direct field access into live kernel objects.
- The BTF helper typedef block ties these types to verifier-visible helper signatures; consumers can use the same header for helper prototypes plus object layouts.

Risks:
- This is highly brittle across kernel versions/configs. Field order, presence, and padding can change; any consumer that hardcodes offsets or assumes a field exists everywhere risks silent breakage.
- Endianness and packing are significant. XFS on-disk structs such as `xfs_dsb`, `xfs_agf`, `xfs_dinode`, `xlog_rec_header` mix `__be*`/`__le*`; reading them as host-endian scalars without conversion is incorrect.
- The chunk contains both on-disk and in-memory representations with similar names (`xfs_dsb` vs `xfs_sb`, `xfs_dinode` vs `xfs_log_dinode`, `xfs_attr3_*` vs in-core `xfs_attr3_i*` forms). Confusing those would produce wrong decoding or tracing output.
- Many arrays are zero-length/flexible tails (`char __data[0]`, `...[0]` records, variable-length log formats). Size is contextual and cannot be inferred from `sizeof` alone.

Study notes:
- Treat this file as ABI/schema data. There is no control flow here; the research value is in understanding layout families and naming conventions.
- For XFS, the visible hierarchy is:
  - filesystem-wide state: `xfs_mount`, `xlog`, `xfs_cil`
  - allocation-group / realtime-group state: `xfs_group`, `xfs_perag`, `xfs_rtgroup`
  - per-object state: `xfs_inode`, `xfs_buf`, `xfs_dquot`
  - tree/navigation machinery: `xfs_btree_cur`, `xfs_btree_ops`, `xfs_da_state`, `xfs_iext_*`
  - deferred-intent logging: the various `*_log_format` and `*_log_item` pairs.
- For tracing-oriented work, start from `trace_event_raw_xfs_*` names matching kernel tracepoints, then map payload fields back to the corresponding XFS runtime structs declared later in the same chunk.
- Because this is only a partial chunk, conclusions should stay at the schema/layout level; behavior, lifetimes, and call paths are not visible here.

### Chunk 10: `chunk-4e3b50ea2ea0-00010-of-00010`

## `sources/bcc/libbpf-tools/s390/vmlinux.h`

This chunk is the tail of a generated kernel type/prototype header for s390 BPF work. It does not implement behavior; it exposes ABI-facing declarations that let libbpf/BPF programs compile against kernel BTF types, tracepoint signatures, and kfunc entry points.

- Purpose: provide compile-time declarations for kernel trace hooks, callback typedefs, opaque types, and BPF kfunc prototypes. This is the compatibility layer a BPF program includes instead of normal in-kernel headers.
- Important symbols:
  - `btf_trace_*` typedefs dominate the chunk. These are function-pointer signatures for many kernel tracepoints/events across ext4, io_uring, memory reclaim/compaction, scheduler, networking, XDP, s390 CIO, and especially XFS.
  - Generic callback typedefs follow, such as `device_iter_t`, `iterate_dir_item_t`, `writepage_t`, `xfs_btree_query_range_fn`, `sendmsg_func`, etc. These define callable kernel callback shapes without implementations.
  - Opaque/incomplete declarations like `struct bpf_iter;`, `struct acpi_device;`, `struct nvmem_cell;` keep the header self-contained when only pointer-level type knowledge is needed.
  - The `/* BPF kfuncs */` block exports many `extern ... __weak __ksym` prototypes such as `bpf_cgroup_acquire`, `bpf_cpumask_*`, `bpf_dynptr_*`, iterator helpers, object lifetime helpers, task/cgroup helpers, workqueue helpers, and a few TCP congestion helpers.
- Configuration and conditional behavior:
  - `#ifndef BPF_NO_KFUNC_PROTOTYPES` gates emission of kfunc prototypes, so consumers can suppress them if needed.
  - `#ifndef BPF_NO_PRESERVE_ACCESS_INDEX` / `#pragma clang attribute pop` shows this file participates in CO-RE preserve-access-index handling.
  - `__weak __ksym` indicates kfunc linkage is symbol-based and optional at load/runtime depending on kernel support.
- Dependencies visible here:
  - Heavy dependence on kernel structs and typedefs from earlier in the same generated header: `struct inode`, `struct sock`, `struct xfs_inode`, `struct bpf_dynptr`, `struct cgroup`, `struct task_struct`, `struct cpumask`, many filesystem/network/mm types.
  - The XFS section is especially large, suggesting tools built against this header may rely on broad filesystem tracing coverage.
- Integration role:
  - This header is an ABI snapshot for the target kernel/arch combination. BPF programs in `libbpf-tools` compile against it to get exact field/type/function signatures matching the kernel BTF exposed on s390.
  - The trace typedefs and kfunc prototypes are the interface boundary between generated kernel metadata and hand-written BPF C sources.
- Risks:
  - Staleness is the main risk: if the running kernel BTF/kfunc set diverges from this generated header, loaders may fail or CO-RE relocations may behave unexpectedly.
  - Because this is declaration-only ABI surface, small kernel signature changes can break consumers silently at compile/load time.
  - `__weak __ksym` prototypes do not guarantee runtime availability; tools must tolerate missing kfuncs on older or differently configured kernels.
  - The huge subsystem surface, especially XFS and tracepoint signatures, increases maintenance burden and makes regeneration correctness important.
- Study notes:
  - Read `btf_trace_*` names as tracepoint schema, not callable APIs; the parameter list tells you exactly what event payload a BPF trace program can expect.
  - The kfunc block is the most actionable part for BPF feature work: resource ownership helpers usually come in acquire/release pairs, iterator helpers in `*_new`/`*_next`/`*_destroy` triplets, and container helpers in create/add/remove forms.
  - Since the file ends with include-guard closure and pragma pop, this chunk is the terminal section of the generated `vmlinux.h`.
