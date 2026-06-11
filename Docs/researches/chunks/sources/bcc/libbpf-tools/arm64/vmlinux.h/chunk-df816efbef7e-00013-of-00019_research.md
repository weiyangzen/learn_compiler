## `sources/bcc/libbpf-tools/arm64/vmlinux.h`

**Purpose**  
Partial view of a very large kernel type header. This chunk is almost entirely `struct`/`union` declarations, with no executable logic. From the file name and content style, this appears to be a generated arm64 kernel layout header used so BPF/libbpf tooling can compile against concrete kernel type layouts.

**Important symbols and visible coverage**  
This span is dominated by kernel ABI/data-layout types across major subsystems:

- Memory and MM: `memory_failure_*`, `memory_tier`, `mempolicy`, `mm_struct`, `mm_walk`, `mmap_state`, `mmu_gather`, `mmu_notifier_*`, mount namespace types.
- MMC/storage/flash/filesystems: `mmc_host`, `mmc_card`, `mmc_request`, `mmc_host_ops`, `mmci_host`, `msdc_host`, `mtd_*`, `nand_*`, `msdos_*`, `meta_*`.
- Networking core: `net`, `net_device`, `net_device_ops`, `netdev_*`, `neigh_*`, `packet_type`, `rtable`, `rt6_info`, bridge types, queue/stat types.
- Netfilter/conntrack: `nf_conn`, `nf_conntrack_tuple*`, `nf_hook_entries`, `nf_log*`, `nf_nat_hook`.
- Netlink: `netlink_callback`, `netlink_sock`, `netlink_table`, `netlink_ext_ack`.
- NFS/RPC: extensive NFSv3/NFSv4 client-side RPC argument/result/state structs such as `nfs_client`, `nfs_server`-adjacent request/response containers, `rpc_task`, `nfs4_session`, `pnfs_layout_*`.
- SoC/device-driver families: many `meson_*`, `msm_*`, `mtk_*`, `mvebu_*`, `mvneta_*`, `mvpp2_*`, `musb_*` hardware driver state structs.

**Dependencies and coupling**  
The chunk depends heavily on kernel-wide types declared elsewhere in the same generated header or upstream kernel headers: `list_head`, `device`, `spinlock_t`, `atomic_t`, `work_struct`, `timer_list`, `clk`, `regmap`, `gpio_chip`, `sk_buff`, `inode`, `page`, `folio`, `sock`, `phylink`, `pci`/MSI helpers, and many enums/typedefs. Many structs contain callback tables (`*_ops`) and embedded kernel objects, so layout compatibility matters more than behavior here.

**Integration role**  
For libbpf tools, the value of this file is type shape, field names, and offsets. The chunk exposes the layouts BPF programs may read from kernel memory for tracing or CO-RE relocation, especially around MM, block/MMC, network stack, netfilter, and NFS internals. The callback-heavy driver structs are present for completeness of the kernel BTF snapshot, even if most BPF tools only touch a small subset.

**Risks**  
- High ABI fragility: these are internal kernel layouts, not stable APIs. Field order/size can drift across kernel versions.
- Large, generated surface area increases the chance of stale definitions if the header is not regenerated with the target kernel BTF.
- Deep embedding of arch-/config-dependent members (`long: 64`, flexible arrays, packed protocol structs, device-specific state) makes manual edits unsafe.
- BPF consumers should avoid assuming all fields exist on all kernels; CO-RE-safe field access matters.

**Study notes**  
- Treat this as a layout catalog, not hand-maintained source.
- Focus first on high-value anchor types: `mm_struct`, `mmc_host`, `net`, `net_device`, `nf_conn`, `nfs_client`, `rpc_task`.
- Callback tables (`*_ops`) reveal subsystem extension points; state structs reveal what BPF probes can inspect.
- Packed wire/protocol structs like `mrq_*`, `nand_onfi_params`, `nfs*_args/res`, and `netlink_*` are especially ABI-sensitive.
