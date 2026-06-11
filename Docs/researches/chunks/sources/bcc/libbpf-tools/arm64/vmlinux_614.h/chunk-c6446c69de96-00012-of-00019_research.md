## `sources/bcc/libbpf-tools/arm64/vmlinux_614.h`

**Purpose**
This chunk is part of an auto-generated kernel type layout header for `arm64`, likely derived from BTF/debug info for a Linux `6.14`-series kernel. It is not executable logic; it is a dense catalog of `struct` layouts, unions, bitfields, and callback signatures that libbpf/BPF tooling can use for compile-time type knowledge and CO-RE-style field access.

**Important symbols and configuration visible here**
The chunk is dominated by subsystem-specific state structs rather than constants or algorithms. Major clusters include:

- `imx_*`, `iproc_*`, `k3_*`, `ls_*`, `mobiveil_*`, `max77620_*`, `marvell_*`, `macb_*`: SoC/platform driver state for clocks, I2C/UART, PCIe, DMA, GPIO, pinctrl, PM domains, MSI, NAND, PHY/regulator, and Ethernet MAC blocks.
- Networking core: `in_device`, `in_ifaddr`, `inet_sock`, `inet_connection_sock`, `ipv6_pinfo`, `inet_diag_*`, `ip_mc_list`, `ip_tunnel_*`, `ipv6_stub`, `ipv6_bpf_stub`.
- Async I/O: a very large `io_uring` cluster including `io_ring_ctx`, `io_kiocb`, `io_uring_sqe`, `io_uring_cqe`, `io_wq`, `io_buffer_list`, `io_timeout`, `io_poll_table`.
- Memory-mapping / DMA / IOMMU: `iomap*`, `iova*`, `iommu_*`, `io_pgtable_*`.
- IRQ core: `irq_desc`, `irq_domain`, `irq_chip_generic`, `irqaction`, `irq_data`.
- Virtualization: extensive `kvm*` arm64 state, including `kvm`, `kvm_vcpu`, `kvm_run`, `kvm_cpu_context`, `vgic_*`, ITS (`its_*`) structures.
- FS / VFS / journaling: `inode_operations`, `journal_s`, `journal_head`, `kernfs_*`, `linux_binprm`.
- Memory management / cgroups: `lruvec`, `mem_cgroup`, `mem_cgroup_per_node`, `memcg_vmstats`, `memblock*`.
- Storage/controller ABI: large `megasas_*` command/control frame definitions.

**Dependencies**
These layouts depend heavily on kernel-wide foundational types and subsystem APIs already implied by field types:

- Core kernel containers and synchronization: `list_head`, `hlist_node`, `rb_node`, `xarray`, `spinlock_t`, `mutex`, `completion`, `wait_queue_head_t`, `timer_list`, `work_struct`, `delayed_work`, `hrtimer`.
- Device model and buses: `device`, `platform_device`, `pci_dev`, `clk`, `regmap`, `gpio_desc`, `phy`, `dma_chan`, `irq_domain`, `mbox_chan`.
- Networking and storage primitives: `sock`, `sk_buff`, `net_device`, `file`, `inode`, `bio`, `request_queue`, `scsi_cmnd`.
- ABI-sensitive integer/endian annotations: `__le16`, `__le32`, `__be32`, packed structs, flexible-array members, and bitfields.

**Integration role**
For `bcc/libbpf-tools`, this header’s role is type fidelity. BPF programs and user-space loaders can refer to kernel structs by name and field offset without shipping kernel sources. In practice:

- Driver/state structs let tracing tools inspect device internals when BTF matches.
- Core structs like `inet_sock`, `io_ring_ctx`, `kvm_vcpu`, `mem_cgroup`, and `irq_desc` are especially valuable for observability tools.
- Wire/firmware ABI structs such as `io_uring_sqe`, `kvm_run`, `megasas_*frame`, `ioctl_*`, and RPC message structs provide exact memory layouts needed for safe decoding.

**Risks and caveats**
- This is kernel-version-specific layout data. Field order, padding, bitfields, and even presence of members can drift across kernels.
- Several renamed duplicates such as `mac_device___2` / `___3` and `instance_attribute___2` indicate name-collision handling by the generator; consumers should not assume these are semantically distinct subsystems without checking upstream context.
- The chunk begins and ends mid-file, so many referenced enums, typedefs, and companion structs are not visible here.
- Packed structs, endian-tagged fields, and flexible arrays (`[0]`) are ABI-sensitive and easy to misuse in BPF or binary decoders.
- Because there are no functions here, behavior must not be inferred from fields alone.

**Study notes**
- Treat this file as a schema, not implementation.
- Prioritize subsystem anchors that are common BPF trace targets: `inet_sock`, `inet_connection_sock`, `io_ring_ctx`, `io_kiocb`, `kvm_vcpu`, `irq_desc`, `mem_cgroup`.
- When reading driver-specific structs, look for embedded framework objects (`clk_hw`, `gpio_chip`, `uart_port`, `icc_provider`, `mbox_controller`) to understand which kernel subsystem owns the object lifecycle.
- Watch for unions/bitfields in UAPI-adjacent structs like `io_uring_sqe`, `kvm_run`, and controller frames; those encode multiple operation modes in one layout.
- For ABI work, endian qualifiers and `__attribute__((packed))` markers are higher-signal than the surrounding driver state.
