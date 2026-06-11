## `sources/bcc/libbpf-tools/arm64/vmlinux_614.h` (chunk `chunk-c6446c69de96-00011-of-00019`)

This chunk is a mid-file slice of a very large kernel type header: almost entirely `struct`/`union`/typedef declarations, with no executable logic. Its purpose is to expose concrete Linux kernel data layouts and callback signatures to code that must compile against kernel ABI-visible types. In this slice, the dominant content is hardware- and subsystem-facing schemas: NXP/Freescale networking/storage (`fman_*`, `fsl_*`, `fsl_mc_*`, `fsl_ifc_*`, `fsl_edma_*`), generic kernel infrastructure (`page`, `folio`, `fs_context`, `fsnotify_group`, `rhashtable`, `genl_family`, `generic_pm_domain`, `gpio_*`, `i2c_*`, `iio_*`), virtualization/interrupts (`kvm_*`, `vgic_*`, `gic_*`), RDMA (`ib_*`), and large NIC/storage driver state for Hisilicon/HNS/HCLGE/HISI SAS (`hclge_*`, `hnae3_*`, `hns3_*`, `hisi_*`, `igb*`).

Important visible symbols/configuration patterns:
- ABI/layout-heavy core structs: `page`, `folio`, `fs_context`, `fscache_cookie`, `fwnode_operations`, `genl_family`, `generic_pm_domain_data`, `gpio_device`, `i2c_adapter_quirks`, `ib_device`, `ib_qp`, `ib_cq`, `kvm_arch`, `vgic_dist`.
- Driver/private state “anchor” structs that likely organize whole subsystems: `fsl_dspi`, `fsl_edma_engine`, `fsl_ifc_ctrl`, `fsl_mc_device`, `fsl_qspi`, `hclge_dev`, `hclge_vport`, `hnae3_handle`, `hns3_nic_priv`, `hisi_hba`, `igb_adapter`, `ib_device`.
- Hardware/firmware command payloads and register blocks: many `__le*`/`__be*`-annotated structs such as `hclge_desc`, `hclge_*_cmd`, `fsl_ifc_*`, `fsl_edma_hw_tcd*`, `gic_*`, `fw_rsc_*`, `ib_flow_spec_*`. These are especially relevant for binary tooling because field order and endianness are explicit.
- Extensive callback tables define subsystem contracts without implementation here: `fpga_manager_ops`, `fs_context_operations`, `fscache_cache_ops`, `fwnode_operations`, `genpd_lock_ops`, `hisi_sas_hw`, `hnae3_ae_ops`, `hnae3_client_ops`, `ib_device_ops`, `iio_info`, `iio_trigger_ops`, `hwspinlock_ops`, `hv_ops`.

Dependencies and integration role:
- The chunk is tightly coupled to kernel-wide primitive types and macros visible by usage: `spinlock_t`, `mutex`, `atomic_t`, `work_struct`, `completion`, `list_head`, `rb_node`, `xarray`, `napi_struct`, `net_device`, `pci_dev`, `device`, `dma_addr_t`, `__leXX`/`__beXX`, `enum ...` tags, and flexible arrays.
- Integration is primarily by composition: high-level objects embed lower-level generic kernel building blocks plus driver-specific command/register/state structures.
- The header’s value is not behavior but cross-subsystem type reachability: eBPF/libbpf or binary-introspection code can name kernel types and field offsets without pulling full in-tree headers.

Risks and caveats visible in this chunk:
- Layout fragility: many structs are hardware-facing or UAPI-like; packed/bitfield/endian-sensitive definitions (`__attribute__((packed))`, bitfields, unions, flexible arrays) are easy to misuse if copied into independent tooling.
- Version coupling: names like `vmlinux_614.h` and the breadth of private driver structs imply strong kernel-version specificity; field offsets are not stable across releases.
- Private-driver internals are mixed with generic kernel structs. Using types like `hclge_dev`, `hisi_hba`, or `igb_adapter` in probes is higher risk than using more stable core structs.
- Many unions overlay incompatible views (`page`, `folio`, `ib_flow_spec`, `glink_msg`, `hclge_vf_vlan_cfg`), so consumers must know the active interpretation from external state not present in this chunk.
- Several zero-length/flexible members (`name[0]`, `buf[0]`, `flows[0]`, etc.) mean object size is context-dependent.

Study notes:
- Read this chunk as a type atlas, not source logic.
- Prioritize stable, high-signal families first: memory (`page`/`folio`), fs/fsnotify, generic netlink, GPIO/I2C/IIO, RDMA core, KVM/GIC.
- Treat vendor driver blocks (`fsl_*`, `hclge_*`, `hns3_*`, `hisi_*`, `igb*`) as register/state maps useful for tracing specific drivers, but not generally portable.
- When mining this header for probes, prefer fields in broadly shared core structs and verify endian/bitfield interpretation for any hardware command or descriptor struct.
