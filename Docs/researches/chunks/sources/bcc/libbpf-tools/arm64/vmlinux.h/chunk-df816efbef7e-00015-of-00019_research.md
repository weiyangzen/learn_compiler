## `sources/bcc/libbpf-tools/arm64/vmlinux.h`

This chunk is a generated type-layout slice from `vmlinux.h`, not hand-written logic. Its role is to mirror kernel BTF/C type definitions so libbpf-based BPF programs can compile against kernel struct layouts and perform CO-RE field access on arm64. The visible range is heavily declaration-only and spans multiple subsystems rather than one coherent module.

**Purpose and integration role**
- Provides ABI-visible struct/type definitions for kernel subsystems that BPF tooling may need to reference.
- Acts as a compile-time bridge between BPF source and the running kernel’s type metadata.
- Because it is generated, naming and ordering reflect kernel BTF more than maintainability; e.g. suffixed names like `rockchip_pcie___2`, `scmi_imx_bbm___2`, `cpg_core_clk___2/___3` are collision-avoidance artifacts.

**Important symbols and subsystem clusters visible here**
- Register map / PMIC / regulator core:
  `regmap`, `regmap_bus`, `regmap_config`, `regmap_irq_chip`, `regulator_dev`, `regulator_config`, `reset_control`.
  These encode register IO callbacks, cache policy, IRQ mapping, and regulator power-control plumbing.
- Block layer / request path:
  `request`, `request_queue`, `rq_qos`, `rq_wait`, `rq_map_data`.
  These are central storage I/O queueing structures; notable for dense callback tables and queue/accounting state.
- Remote processor / messaging:
  `rproc`, `rproc_ops`, `rproc_vdev`, `rpmsg_driver`, `rpmsg_endpoint_ops`.
  These define firmware loading, resource tables, virtio vrings, and endpoint messaging contracts.
- RPC/XDR/NFS transport:
  `rpc_clnt`, `rpc_xprt`, `rpc_xprt_ops`, `rpc_rqst`, `rpc_program`, `xdr_buf`.
  This is a large callback-driven transport stack with explicit timeout, queue, and credential state.
- Scheduler / runtime:
  `rq`, `sched_class`, `sched_entity`, `sched_dl_entity`, `sched_domain`, `root_domain`.
  These are core scheduler runqueue/domain structures; field stability is especially kernel-version-sensitive.
- SCMI / SCPI firmware management:
  `scmi_handle`, `scmi_protocol_handle`, `scmi_xfer`, `scmi_clock_info`, `scmi_sensor_info`, `scmi_perf_proto_ops`, `scpi_ops`.
  These form a broad firmware protocol surface with many protocol-specific message structs and ops tables.
- Storage / MMC / SDHCI / SCSI:
  `sdhci_host`, `sdhci_ops`, `sdio_func`, `scsi_device`, `scsi_host_template`, `scsi_cmnd`, `scsi_disk`.
  These define controller-private state, transport ops, and command descriptor layouts.
- Networking packet core:
  `sk_buff`-related companions such as `skb_shared_info`, `skb_frag`, `skb_gso_cb`, `sk_psock`.
  Relevant for BPF packet/socket work due to direct data-layout coupling.
- SoC/vendor driver-private state:
  many `rockchip_*`, `renesas_*`, `rk*`, `rzg2l_*`, `rzv2h_*`, `rzv2m_*`, `samsung_*`, `sh_*`, `smsc911x_*`, `sky2_*`.
  These are mostly per-driver runtime containers: MMIO bases, clocks, reset lines, DMA rings, IRQ data, pinctrl configs, PHY state.

**Dependencies and configuration signals**
- Almost every declaration depends on core kernel container types such as `struct device`, `list_head`, `rb_node`, `mutex`, `spinlock_t`, `work_struct`, `completion`, `clk`, `regmap`, `gpio_desc`, `phy`, `generic_pm_domain`, `irq_domain`.
- Endianness-annotated wire/storage fields are common: `__le32`, `__be16`, etc., especially in SCMI, RPMB, SCSI, and descriptor structs.
- Heavy use of callback tables (`*_ops`, function pointers) indicates subsystem polymorphism; behavior lives elsewhere, not in this header.
- Bitfields appear throughout (`request_desc_header`, `report_general_resp`, many vendor EEPROM/protocol structs), making exact layout compiler/ABI-sensitive.

**Risks**
- This is kernel-layout data, so field offsets, presence, padding, and even struct existence vary with kernel version/config. Any BPF program reading these directly must rely on CO-RE relocation rather than hard-coded offsets.
- Driver-private structs (`rockchip_*`, `samsung_*`, `rzg2l_*`, etc.) are especially unstable compared with generic kernel UAPI types.
- Partial-chunk reading is dangerous for semantic understanding: many referenced enums, nested structs, and helper types are outside this excerpt.
- Generated duplicate-suffix names and anonymous unions/structs reduce readability and make manual reasoning error-prone.

**Study notes**
- Read this file by subsystem prefix, not linearly. Prefixes (`regmap_`, `rpc_`, `scmi_`, `sdhci_`, `scsi_`, `rockchip_`, `samsung_`) are the clearest organizing signal.
- Distinguish generic framework types from driver-private state holders:
  generic examples: `regmap`, `request_queue`, `rpc_xprt`, `scmi_protocol_handle`, `sdhci_host`, `scsi_device`;
  private examples: `rockchip_usb2phy`, `sdhci_msm_host`, `samsung_ufs_phy`, `rtsn_private`.
- In BPF research, prioritize generic structs that are likely tracing targets; vendor-private structs are useful only if a probe attaches to that exact driver path.
- Since this chunk contains declarations only, behavioral analysis should come from the C implementation files that consume these structs, not from `vmlinux.h` itself.
