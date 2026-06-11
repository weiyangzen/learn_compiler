## `sources/bcc/libbpf-tools/powerpc/vmlinux.h`

This chunk is a partial view of a generated kernel type header for PowerPC, meant to expose Linux kernel BTF-derived layouts to `libbpf-tools`. Its purpose is ABI description, not business logic: it provides concrete C type layouts, function-pointer signatures, enums-in-struct fields, flexible-array members, and endianness-tagged on-disk/network structures so BPF programs and related tooling can compile against kernel object models.

Important visible symbol groups:
- Memory/VMA core: `vm_area_struct`, `vm_fault`, `vm_operations_struct`, `vm_special_mapping`, `vm_struct`, `vmap_area`, `vmap_block`, `vmap_node`, `writeback_control`, `wb_writeback_work`.
- Device/virt stack: `virtio_device`, `virtio_net_hdr`, `vio_dev`, `vio_driver`, `vga_device`, `vhost_task`.
- Network data path: VLAN types (`vlan_dev_priv`, `vlan_hdr`, `vlan_info`), XDP/AF_XDP types (`xdp_frame`, `xdp_buff_xsk`, `xdp_sock`, `xdp_umem`, `xsk_buff_pool`), XFRM/IPsec types (`xfrm_state`, `xfrm_policy`, `xfrm_mode_cbs`, `xfrm_type`, `xfrm_dst`).
- Workqueue/scheduler infra: `worker`, `worker_pool`, `workqueue_struct`, `wq_flusher`, `wq_node_nr_active`.
- Filesystem-heavy region: extensive XFS internal and on-disk structs such as `xfs_mount`, `xfs_inode`, `xfs_trans`, `xfs_log_item`, `xlog`, `xfs_btree_cur`, `xfs_dinode`, `xfs_sb`, `xfs_agf`, `xfs_agi`, `xfs_attr*`, `xfs_dir*`, quota/log intent items, and recovery metadata.

Dependencies and integration role:
- This header depends on many kernel primitive types being already defined or generated elsewhere in the same header: `spinlock_t`, `atomic_t`, `list_head`, `rb_node`, `net_device`, `page`, `task_struct`, `uuid_t`, `__be*`/`__le*`, etc.
- Function-pointer fields mirror kernel callback APIs, so tools can describe subsystem hooks without including live kernel headers.
- The visible XFS, XDP, XFRM, VLAN, VMA, and workqueue structs indicate this header supports tracing/probing across filesystem, memory-management, networking, and asynchronous execution paths.

Risks and ABI notes:
- The many `long: 64;` entries are anonymous bitfield/padding artifacts from BTF generation; they signal layout preservation and make manual reading/error-prone editing unsafe.
- Layout is architecture- and kernel-build-specific. PowerPC sizes, alignment, and field ordering can differ from x86 or from another kernel release.
- Packed/on-disk structs (`__attribute__((packed))`, `__be*`, `__le*`) are especially sensitive: `xfs_*`, `vfs_cap_data`, `virtio_net_hdr`, `xcede_latency_record` reflect serialized ABI rather than in-memory convenience types.
- Flexible arrays (`[0]`) and embedded callback tables mean consumers must avoid assuming object size from the visible prefix alone.
- Because this is only a chunk, any conclusions about completeness of a subsystem’s definitions should be avoided.

Study notes:
- Treat this file as generated schema for CO-RE/BTF-based access, not hand-maintained kernel source.
- For tracing work, start from high-value roots here: `vm_area_struct` for MM, `xdp_sock`/`xdp_frame` for packet path, `xfrm_state`/`xfrm_policy` for IPsec, `xfs_inode`/`xfs_mount`/`xlog` for XFS.
- When reading subsystem structs, separate “runtime control objects” (`xfs_mount`, `worker_pool`, `virtio_device`) from “wire/on-disk formats” (`xfs_dsb`, `xfs_dinode`, `virtio_net_hdr`, `xfrm_algo*` payload structs).
