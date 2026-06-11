## `sources/bcc/libbpf-tools/arm64/vmlinux.h`

This chunk is declarative kernel type metadata: a large cross-subsystem catalog of struct layouts, callback tables, flags, and wire-format records. There is no executable logic here; the value is ABI shape. In a `libbpf-tools/arm64` context, the integration role of this file is to expose arm64 kernel layout information to consumers that must match in-kernel types exactly.

Purpose and visible coverage:
- Cgroup and scheduler/resource-control state: `cgroup`, `cgroup_root`, `cgroup_subsys`, `css_set`, `cpuset`, `cpuacct`, `dev_cgroup`, `cpufreq_policy`, `cpufreq_driver`, `cpuidle_*`, `cpu_topology`, `cpuinfo_arm64`.
- USB/platform controller state: `usb_otg`, `otg_fsm`, `ci_hdrc`, `ci_hw_ep`, `ci_role_driver`, `ci_hdrc_platform_data`, `ci_hdrc_imx_data`.
- Clock/power framework: `clk`, `clk_core`, `clk_ops`, `clk_regmap`, many SoC/provider clock structs, `clocksource`, `clockgen`, `cpg_mssr_info`, `cpg_mssr_priv`.
- Storage/memory-controller side: `mtd_info`, `nand_device`, `nand_chip`, `nand_controller`, `nand_ecc_ctrl`, `denali_controller`, `dataflash`, `cqhci_host`, `cqspi_st`.
- DMA/memory-sharing primitives: `dma_buf`, `dma_buf_attachment`, `dma_buf_ops`, `dma_resv`, `dma_fence`, `dma_map_ops`, `dma_pool`, `dma_pl330_chan`.
- Device-management and networking control planes: `devlink` plus its `*_ops` tables, `dsa_switch`/`dsa_switch_ops`, `dpaa2_eth_priv`, `dpaa_priv`, many `dpni_*`, `dprc_*`, `dpmac_*`, `dpio_*` command/response structs.
- Firmware/error/protocol records: `cmd_clk_*`, `cmd_debug_*`, `cmd_i2c_xfer_*`, `cper_*`, `cxl_*`, CMIS payload structs, compat syscall ABI structs (`compat_*`).

Important symbols/configuration patterns:
- Callback-heavy interfaces define subsystem behavior through ops tables: `cgroup_subsys`, `clk_ops`, `ci_role_driver`, `cpufreq_driver`, `devlink_ops`, `dsa_switch_ops`, `dma_buf_ops`, `nand_chip_ops`, `nand_controller_ops`, `dw_mci_dma_ops`.
- Many structs are configuration carriers rather than runtime state: `ci_hdrc_platform_data`, `cpufreq_dt_platform_data`, `dev_pm_opp_config`, `cpsw_ale_params`, `dw_mci_board`, `dw_mci_drv_data`, `dpni_link_cfg`, `dpni_pools_cfg`.
- Hardware/firmware RPC and register-facing layouts are explicit and ABI-sensitive: `__attribute__((packed))`, `__le*`, `__be*`, fixed-size arrays, and bitfields appear frequently in management commands and error records.

Dependencies visible in the chunk:
- Core kernel infrastructure types: `list_head`, `hlist_*`, `mutex`, `spinlock_t`, `work_struct`, `delayed_work`, `completion`, `kref`, `notifier_block`, `device`, `net_device`, `platform_device`, `regmap`, `device_node`, `seq_file`.
- Integer and endian-specific kernel typedefs drive the binary contract: `u8/u16/u32/u64`, `__le16/__le32/__le64`, `__be16/__be32/__be64`.
- Many forward declarations show this header is a hub, not an owner, of subsystem definitions.

Risks and ABI notes:
- Layout drift risk is high: these definitions are dominated by field order, padding, and embedded subobjects.
- Zero-length/flexible-array style members are common (`psi_files[0]`, `ancestors[0]`, `regs[0]`, `data[0]`, `clks[0]`), so size calculations must not assume standalone object completeness.
- Packed structs, bitfields, and anonymous unions make offset/endianness mistakes easy, especially for firmware command blocks and error records.
- Generated name disambiguation is visible (`chip_data___2`, `cpg_core_clk___3`, `clk_regmap___2`), which is a sign that identical source type names were mechanically renamed; downstream code should key off field layout, not cosmetic type naming.
- Several structs mix host-endian scalar fields with little/big-endian wire fields inside the same family (`dpni_*`, `cper_*`, `cmd_*`), so consumer code must treat them differently.

Study notes:
- For subsystem research, start from the top-level runtime object and its ops table: `cgroup` + `cgroup_subsys`, `clk_core` + `clk_ops`, `devlink` + `devlink_ops`, `dsa_switch` + `dsa_switch_ops`, `nand_chip` + `nand_chip_ops`.
- For binary/protocol work, prioritize the packed request/response structs and endian-marked fields over the surrounding runtime state.
- Because this is only a chunk, treat it as a partial layout reference rather than a complete subsystem map.
