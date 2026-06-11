## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

Partial `vmlinux` type dump for LoongArch, exposing kernel layout/ABI metadata rather than executable logic. This chunk is dominated by struct, union, typedef, bitfield, flexible-array, and callback-table declarations; its main value is preserving exact in-kernel memory layouts for BPF/libbpf-side compilation and field access.

Purpose and visible scope:
- Large cross-subsystem type surface spanning MM (`mm_walk`, `mmu_gather`, `mmu_notifier*`), mount/ns (`mnt_namespace`, `mount`, `nsproxy`), modules (`module`, `module_kobject`, `module_attribute`), networking (`net`, `net_device`, `net_device_ops`, neighbour/route/bridge/netfilter/netlink/nexthop/MPTCP), storage (`nvme_*`, `nvmem_*`), filesystems/RPC (`nfs*`, `nfsd*`, `rpc_*`), device tree (`of_*`), and various driver-private structs.
- This is layout data, not policy code. The “important symbols” are the anchor structs and ops tables that other code can safely introspect when BTF/CO-RE matches.

Important symbols and configuration surfaces visible here:
- Core kernel object roots: `module`, `mount`, `net`, `net_device`, `nfs_client`, `nfs_server`, `nvme_ctrl`, `nvme_dev`, `nsproxy`.
- Callback/ops tables that define subsystem integration points: `mmu_notifier_ops`, `mptcp_sched_ops`, `net_device_ops`, `ndisc_ops`, `neigh_ops`, `msi_domain_ops`, `netfs_request_ops`, `nfs_rpc_ops`, `nvme_ctrl_ops`, `nfsd4_layout_ops`, `nfsd4_operation`.
- ABI-sensitive packed/protocol structs: `nvme_command` and command variants, `nvme_completion`, `nvmf_*`, `msdos_partition`, `mpt3_ioctl_*`, `nlmsghdr`, `nlattr`, `ndmsg`, `nf_conntrack_tuple`, many NFS/NFSD XDR-facing request/response structs.
- Exact layout hazards are visible throughout: flexible arrays (`... [0]`, `[1]`), anonymous unions, duplicated “status/reset” overlay unions, many bitfields, `__attribute__((packed))`, and explicit endian-tagged fields (`__le*`, `__be*`).

Dependencies and integration role:
- Heavy dependence on kernel primitive/container types that are only forward-declared here (`struct sock`, `struct inode`, `struct sk_buff`, `struct device`, `struct rpc_task`, etc.). This header assumes the consumer only needs layout/type names, not implementations.
- Integration-wise, these declarations let BPF/libbpf tooling compile probes against stable field names while deferring final offset resolution to BTF/CO-RE. The chunk is especially relevant for tracing networking, NFS/NVMe, namespace, and module internals.

Risks:
- Extremely version- and config-sensitive. Field order, bitfields, array sizes, and optional members can drift across kernel releases or config variants; any direct non-CO-RE offset assumptions would be fragile.
- Protocol-facing structs (`nvme_*`, `nl*`, `nfs*`, `mpt3_ioctl_*`) are endian- and packing-sensitive; misuse can silently corrupt decoding.
- Flexible-array and zero-length-array members mean “size of struct” is often not the full object shape.
- The header exposes many private driver/internal structs (`mvs_*`, `mvumi_*`, `mraid_*`), which are poor long-term probe targets unless strictly necessary.

Study notes:
- Treat this chunk as a schema catalog. Start from top-level anchors (`net`, `net_device`, `module`, `nfs_client`, `nvme_ctrl`) and then follow their embedded ops tables and linked-list members.
- For eBPF research, the most probe-relevant clusters in this slice are:
  `net`/`net_device`/`net_device_ops`,
  `neigh*`/`nf_*`/`netlink_*`,
  `mptcp_*`,
  `nfs_*`/`nfsd_*`,
  `nvme_*`.
- When reading, separate “state carrier” structs from “operations table” structs; that is the main architectural pattern in this chunk.
