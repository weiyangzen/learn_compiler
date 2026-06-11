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
