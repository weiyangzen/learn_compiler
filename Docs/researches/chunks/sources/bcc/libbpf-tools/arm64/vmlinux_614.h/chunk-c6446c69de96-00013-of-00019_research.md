## `sources/bcc/libbpf-tools/arm64/vmlinux_614.h`

This chunk is a mid-file slice of an auto-generated kernel type header, not handwritten logic. Its purpose is to mirror Linux 6.14 arm64 kernel C layout information for `bcc/libbpf-tools`, so BPF-side code can name kernel structs, fields, bitfields, flexible arrays, and packed protocol layouts with correct offsets. The visible region is heavily layout-oriented and ABI-sensitive.

Important symbols in this chunk fall into a few clusters:
- Core MM types: `mm_struct`, `mm_walk`, `mm_walk_ops`, `mmu_gather`, `mmu_notifier_*`, `mmap_state`, `vma_munmap_struct`, `memory_*`, `mempolicy`. These are central for tracing address spaces, page-table walks, reclaim/migration, and notifier activity.
- Storage / flash / MMC: `mmc_host`, `mmc_card`, `mmc_request`, `mmc_data`, `mmc_queue`, `mmc_blk_data`, `mmci_host`, `msdc_host`, `mtd_*`, `nand_*`, `nand_onfi_params`, `nand_jedec_params`. These encode driver-private and subsystem-wide state for block/flash instrumentation.
- Driver/vendor-private SoC types: many `meson_*`, `mtk_*`, `mvebu_*`, `mvneta_*`, `mvpp2_*`, `musb_*`, `mtu3_*`, `netsec_*`. These are useful only if probes target those drivers specifically; portability is low.
- Core networking: `net`, `net_device`, `net_device_ops`, `netdev_*`, `neigh_*`, `netlink_*`, `nexthop`, `nf_*`, `nf_conn`, `net_bridge*`. These are the most relevant types for tracing packet paths, device state, bridge/FDB, conntrack, netfilter, and netlink control paths.
- NFS/RPC: `nfs_client`, `nfs_server`-adjacent request/response structs, `nfs4_*`, `rpc_task`, `nfs_pgio_*`, `nfs_commit_*`, `pnfs_*`. This section is rich in RPC argument/result layout definitions and NFSv4 state machinery.

Dependencies are almost entirely other kernel declarations rather than local logic. The chunk uses:
- Forward-declared subsystem types (`struct task_struct`, `struct device`, `struct page`, `struct rpc_clnt`, `struct bpf_prog`, etc.).
- Embedded kernel primitives (`spinlock_t`, `mutex`, `wait_queue_head_t`, `list_head`, `hlist_head`, `rb_root`, `xarray`, `completion`).
- Flexible arrays and zero-length trailing members (`private[0]`, `cmds[0]`, `priv[0]`, `array[0]`), which matter for size/offset calculations.
- Bitfields and packed structs (`__attribute__((packed))` on request/firmware/protocol layouts), which are especially sensitive to compiler/kernel-version changes.

Integration role: this file is effectively a static snapshot of kernel BTF translated into C. libbpf/BCC tools include it so probes can dereference kernel memory safely for the matching kernel release. In this chunk, the highest-value integration points are common kernel objects (`mm_struct`, `module`, `net`, `net_device`, `nf_conn`, `nfs_client`) because those are common trace targets across tools; vendor driver structs mostly support narrowly targeted probes.

Risks and caveats:
- Version coupling is the main risk. Field order, padding, bitfields, and even presence of members are kernel-build specific.
- The file mixes stable subsystem structs with highly unstable driver-private structs; the latter are poor portability targets.
- Several names are generator-suffixed (`clk_regmap___2`, `mtk_pinctrl___2`) and should be treated as raw emitted type names, not semantic APIs.
- Flexible arrays, packed protocol structs, and unions make naive `sizeof`/offset assumptions dangerous in BPF code.
- This chunk ends mid-definition at `struct nfs_release_lockowner_data`, so it is not a complete view of the file or even the final NFS block.

Study notes:
- Treat this header as layout metadata, not behavior documentation.
- For tracing, prioritize subsystem anchor structs with broad visibility: `mm_struct`, `net`, `net_device`, `module`, `nf_conn`, `mmc_host`, `nfs_client`.
- When reading a struct here, distinguish subsystem-public objects from driver-private state bags; the former are better probe attachment targets.
- Any tool built against this header should be validated against the exact target kernel/BTF, especially for networking, MM, and storage structs with dense bitfields or trailing private storage.
