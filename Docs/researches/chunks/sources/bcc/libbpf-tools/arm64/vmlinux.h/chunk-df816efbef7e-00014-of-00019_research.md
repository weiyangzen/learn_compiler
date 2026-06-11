## `sources/bcc/libbpf-tools/arm64/vmlinux.h`

This chunk is a generated `vmlinux.h` type snapshot, not handwritten logic. Its purpose is to expose kernel BTF-derived type layouts to libbpf/BPF programs on `arm64`, so the main value here is ABI shape: struct names, field order, bitfields, flexible arrays, and callback signatures.

Important visible symbol clusters:
- NFS/RPC/lockd: `nfs_rpc_ops`, `nfs_server`, `nfs_subversion`, `nfs_unlinkdata`, `nfs_renamedata`, `nlm_*`, `pnfs_*`. These define client/server operation tables, async RPC task payloads, lock manager state, and pNFS layout/commit plumbing.
- Networking core/control plane: `nh_*` nexthop structs, `nlattr`/`nla_policy`, `nlmsghdr`, `packet_sock`, `page_pool`, `phy_*`, `phylink*`, `proto`, `proto_ops`, `raw_sock`, `ping*`, `qdisc*`. This is a dense map of netlink ABI, packet sockets, PHY/phylink state, and socket protocol vtables.
- Device/firmware/security: `nvmem_*`, `optee*`, `pstore_*`, `power_supply*`, `ptp_*`, `proc_*`, `property`, `public_key*`, `pkcs7_*`. These capture framework object layouts and userspace-facing ioctl/message payloads.
- Bus/device model: `pci_*`, `pcie_*`, `platform_*`, `pnp_*`, `pinctrl*`, `pinmux*`, `pwm_*`, `phy_provider`, `of_*`. These are key for tracing enumeration, power management, IRQ routing, and driver binding.
- Vendor/platform blocks: many `qcom_*`, `rcar_*`, `ravb_*`, `owl_*`, `omap_*`, `npcm_*`, `nxp_*`, `orion_*`, `pl0xx_*` structs. They mostly represent driver-private state and SoC-specific register/config abstractions.
- Core kernel/MM/scheduling/observability: `zone`, `pglist_data`, `per_cpu_pages`, `page_pool`, `perf_*`, `rcu_*`, `pid*`, `poll_*`, `pipe_*`. These are high-value tracing targets because they describe allocator state, perf ring buffers, RCU bookkeeping, and procfs/pid namespaces.

Dependencies visible in the chunk are almost entirely other kernel framework types: `list_head`, `rb_node`, `xarray`, `work_struct`, `delayed_work`, `completion`, `mutex`, `spinlock_t`, `atomic_t`, `kref`, `device`, `net_device`, `inode`, `dentry`, `rpc_task`, `tee_context`, `clk`, `regmap`, `reset_control`, `pci_dev`, `phy`, `i2c_adapter`, `virtqueue`, and many function-pointer interfaces. The file integrates by letting BPF code compile against these concrete layouts without including kernel headers directly.

Risks:
- Layouts are kernel-build specific. Any field offset, bitfield packing, or flexible-array change can break non-CO-RE assumptions.
- This file mixes stable userspace ABI structs (`nlmsghdr`, `perf_event_attr`, `ptp_*`) with unstable internal structs (`pci_dev`, `nfs_server`, `rcu_state`, driver privates). Only the former are relatively durable.
- Many structs embed callbacks/vtables (`*_ops`, `*_driver`, `proto_ops`); for BPF research these are useful as topology markers, but dereferencing function pointers may be verifier- or safety-limited.
- Partial chunk only shows declarations/layouts, not semantics or lifetimes; ownership rules must come from implementation files.

Study notes:
- Treat this as a kernel type index. Start from a subsystem prefix (`nfs_`, `pci_`, `phy_`, `qcom_`, `perf_`, `rcu_`) and follow embedded objects/callback tables.
- For BPF work, prioritize field-stable observational structs and avoid relying on private driver fields unless the target kernel is pinned.
- Flexible arrays (`[0]`) and packed/bitfield structs in this chunk are especially ABI-sensitive and worth double-checking before building probes.
