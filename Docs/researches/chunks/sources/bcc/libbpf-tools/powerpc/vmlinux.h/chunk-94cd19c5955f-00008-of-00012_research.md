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
