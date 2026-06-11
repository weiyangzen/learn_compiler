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
