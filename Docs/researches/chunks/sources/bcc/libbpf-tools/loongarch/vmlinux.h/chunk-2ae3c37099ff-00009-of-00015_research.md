## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

This chunk is a generated kernel BTF header slice for LoongArch, not handwritten library logic. Its purpose is to give libbpf/eBPF programs exact C type layouts for CO-RE field access against the target kernel. The visible range is an alphabetic mid-file segment spanning major kernel subsystems rather than one cohesive feature.

Important symbols and visible clusters:
- VM/MM and VFS internals: `mm_walk`, `vma_munmap_struct`, `mmap_state`, `mmu_gather`, `mmu_notifier_*`, `mnt_namespace`, `mount`, `mountpoint`, `module`.
- Networking core and per-netns state: `net`, `netns_ipv4`, `netns_ipv6`, `netns_nf`, `netns_xfrm`, `net_device`, `net_device_ops`, `netdev_queue`, `netdev_rx_queue`, `neigh_table`, `neighbour`, `packet_type`, `netlink_*`, `nexthop` / `nh_*`.
- Transport/protocol state: large `mptcp_*` families, `nf_conn*`, `nf_hook_*`, `nf_logger`, `ndisc_*`.
- Storage and driver-facing ABI structs: `nvme_command`, `nvme_completion`, `nvme_ctrl`, `nvme_dev`, `nvme_ns*`, `nvmf_*`, `nvmem_*`, `mpt3_*`, `mvs_*`, `mvumi_*`.
- NFS/NFSD/RPC/XDR: dense client/server state such as `nfs_client`, `nfs_server`, `nfs_inode`, `nfs4_*`, `nfsd4_*`, `rpc_task`, `xdr_stream`, `svc_fh`.

Dependencies and integration role:
- Almost every type depends on other kernel-private structs, enums, typedefs, and fixed-width endianness types (`__le*`, `__be*`, `u32`, `spinlock_t`, `list_head`, etc.) defined elsewhere in the same generated header.
- eBPF programs include this file to compile against kernel layouts without manually reproducing them. The chunk is especially relevant for tracing low-level kernel networking, filesystem, mount, module, and storage activity.
- Because this is LoongArch-specific `vmlinux.h`, the layouts reflect one kernel build/config/arch combination.

Risks:
- Extremely ABI-sensitive: field order, bitfields, flexible arrays, and padding are kernel-version dependent. Any probe that hardcodes offsets outside CO-RE relocation support is fragile.
- Many types here are internal-only and unstable across kernels, especially `net_device`, `netns_*`, `module`, `nfs4_*`, `nfsd4_*`, and `nvme_*`.
- This chunk is partial, so some referenced types/functions/enums are only forward-declared here; interpretation must stay limited to visible layouts.
- Duplicated anonymous/unionized layouts and bitfields in generated output can be hard to map back to original kernel headers.

Study notes:
- Treat this file as a layout catalog, not behavior documentation.
- For research, group by subsystem rather than reading linearly: networking (`net*`, `nf*`, `nd*`, `nh*`), NFS (`nfs*`, `nfsd*`, `rpc*`, `xdr*`), storage (`nvme*`, `nvmem*`, `mpt3*`, `mvs*`, `mvumi*`), and memory/mount/module state.
- Focus on structs actually consumed by the BPF tools in this repo; most of this chunk is ambient type coverage generated from kernel BTF.
