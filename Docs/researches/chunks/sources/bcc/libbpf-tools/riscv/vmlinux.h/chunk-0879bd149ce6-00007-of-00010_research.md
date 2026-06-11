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
