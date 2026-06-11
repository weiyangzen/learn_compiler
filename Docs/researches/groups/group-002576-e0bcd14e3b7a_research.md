## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/vport.c`
Purpose: mlx5 vport control/query layer for NIC/HCA firmware commands: state, MAC/MTU/VLAN/promisc, GUIDs, RoCE, counters, multiport affiliation, and “other function” caps. Important symbols: `mlx5_query_*` / `mlx5_modify_*`, `mlx5_roce_en_lock`, `mdev->roce.roce_en`, `MLX5_SET/GET/ADDR_OF`, capability gates like `MLX5_CAP_GEN(_2)` and `vport_group_manager`. Dependencies/integration: sits directly on mlx5 command mailboxes (`mlx5_cmd_exec*`), eswitch helpers, and exported symbols used by upper mlx5 subsystems. Risks/study notes: many operations depend on exact FW ABI fields and `other_vport` semantics; several APIs silently special-case vport 0 / ECPF / dual-port devices; RoCE enable is refcounted and serialized, so mismatched enable/disable calls or failed transitions are easy failure points.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/wc.c`
Purpose: runtime write-combining support probe using a synthetic SQ/CQ pair and BlueFlame doorbells. Important symbols: `mlx5_wc_support_get()`, `mlx5_core_test_wc()`, `mlx5_wc_post_nop()`, `mlx5_wc_poll_cq()`, `TEST_WC_*` sizing constants, optional ARM64 NEON fast path in `mlx5_iowrite64_copy()`. Dependencies/integration: builds on `wq.[ch]`, CQ/SQ core create/modify/destroy ops, bfreg allocation, CQ polling, and per-device `wc_state` / `wc_state_lock`; SF devices inherit parent WC result. Risks/study notes: correctness depends on CQE ownership rules and memory barriers around WQE visibility / doorbells / CQ consumption; unsupported state is inferred from returned `wqe_counter`, so this is tightly coupled to device behavior.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/wq.c`
Purpose: alloc/free and reset helpers for mlx5 work-queue backing storage: cyclic WQs, combined QP WQs, CQ WQs, and linked-list WQs. Important symbols: `mlx5_wq_cyc_create()`, `mlx5_wq_qp_create()`, `mlx5_cqwq_create()`, `mlx5_wq_ll_create()`, `mlx5_wq_destroy()`, plus `mlx5_wq_ll_init_list()`. Dependencies/integration: uses doorbell allocator and fragmented buffer allocator, consumes log-size/stride fields from firmware context blobs, and feeds higher mlx5 queue objects. Risks/study notes: queue layout math is low-level and page-sensitive, especially the QP path where SQ may share the same page region as RQ; failures must unwind DB and frag-buf ownership correctly.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/wq.h`
Purpose: queue data structures and inline primitives for mlx5 WQ/CQ handling. Important symbols: `struct mlx5_wq_cyc`, `mlx5_cqwq`, `mlx5_wq_ll`, `mlx5_wq_ctrl`; inline helpers for size/full/empty, counter-to-index conversion, DB record updates, CQE ownership checks, and CQE access for 64B vs 128B stride. Dependencies/integration: depends on mlx5 IFC/CQ/QP headers and `mlx5_frag_buf_*` APIs; shared by queue producers/consumers across mlx5 core. Risks/study notes: many users rely on these helpers for barrier-sensitive producer/consumer behavior, and `mlx5_cqwq_get_cqe()` / enhanced completion ownership logic is fundamental to avoiding stale CQ reads.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/Kconfig`
Purpose: build toggle for the BlueField out-of-band Gigabit Ethernet driver. Important configuration: `CONFIG_MLXBF_GIGE` is `tristate`, depends on `(ARM64 && ACPI) || COMPILE_TEST`, selects `PHYLIB`. Integration role: gates the whole `mlxbf_gige` subtree. Study note: ACPI and ARM64 assumptions are explicit; this is a platform driver, not a generic PCI NIC.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/Makefile`
Purpose: object composition for the BlueField GigE driver. Important configuration: `mlxbf_gige-y` aggregates ethtool, interrupt, main, MDIO, RX, and TX units into `mlxbf_gige.o`. Integration role: shows the driver is split by functional plane rather than per-hardware-generation.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige.h`
Purpose: central private header for the BlueField GigE driver: queue sizing limits, MMIO/DMA assumptions, stats, MDIO gateway description, link callbacks, and the `struct mlxbf_gige` device state. Important symbols: RX/TX ring limits, 2KB buffer / 4KB DMA-page constraints, filter/IRQ indices, `struct mlxbf_gige_stats`, `struct mlxbf_gige_mdio_gw`, function prototypes. Dependencies/integration: pulled by all driver C files; encodes software-visible TX/RX WQE/CQE layouts that must match hardware. Risks/study notes: fixed-size `rx_skb[]` / `tx_skb[]` arrays are bounded by compile-time maxima, so runtime queue size changes must stay within those limits.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_ethtool.c`
Purpose: ethtool hooks for registers, ring params, driver stats, pause params, and pause counters. Important symbols: `mlxbf_gige_ethtool_ops`, stat key array, `mlxbf_gige_llu_counters_enabled()`. Dependencies/integration: reads MMIO/LLU registers via offsets from `mlxbf_gige_regs.h`, exposes cached-plus-live counters from `struct mlxbf_gige_stats`. Risks/study notes: pause stats are only meaningful if LLU counters are enabled; stats ordering must stay synchronized with `mlxbf_gige_ethtool_stats_keys[]`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_intr.c`
Purpose: IRQ handlers and registration for error, RX, and LLU/PLU interrupts. Important symbols: `mlxbf_gige_error_intr()`, `mlxbf_gige_rx_intr()`, `mlxbf_gige_request_irqs()`, `mlxbf_gige_free_irqs()`. Dependencies/integration: updates software stats, acknowledges latched error bits in `INT_STATUS`, and hands RX work to NAPI. Risks/study notes: RX interrupt enable/disable is partly hardware-managed (`INT_MASK` bit auto-set), so the true rearm path lives in NAPI code, not the IRQ handler.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_main.c`
Purpose: platform-driver entrypoint and netdev lifecycle: probe/remove/shutdown, open/stop, MAC initialization, stats export, PHY attachment, and BF2/BF3 link-mode handling. Important symbols: `mlxbf_gige_probe()`, `mlxbf_gige_open()/stop()`, `mlxbf_gige_clean_port()`, `mlxbf_gige_initial_mac()`, `mlxbf_gige_link_cfgs[]`, `mlxbf_gige_netdev_ops`. Dependencies/integration: binds ACPI resources, MDIO bus, PHYLIB, NAPI, IRQs, RX/TX init helpers, and ethtool/netdev ops into one platform netdev. Risks/study notes: `hw_version` indexes `mlxbf_gige_link_cfgs[]` without a local bounds check after probe; open/stop sequencing depends on clean-port reset semantics and cached counter preservation.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_mdio.c`
Purpose: MDIO bus implementation for BF2/BF3 gateway hardware, including clock-period programming from PLL registers. Important symbols: per-generation `mlxbf_gige_mdio_gw_t[]`, `calculate_i1clk()`, `mdio_period_map()`, `mlxbf_gige_mdio_create_cmd()`, read/write ops, `mlxbf_gige_mdio_probe()`. Dependencies/integration: uses platform resources for MDIO and clock MMIO, exposes a Linux `mii_bus`, and selects BF2/BF3 register layouts from per-generation headers. Risks/study notes: command completion and lock release depend on clearing the GW register after reads/writes; PLL/clock math directly affects MDC timing, so wrong resource selection or stale ACPI tables can break PHY access.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_mdio_bf2.h`
Purpose: BF2-specific MDIO gateway/config register definitions. Important symbols: GW field masks/shifts and composed default config `MLXBF2_GIGE_MDIO_CFG_VAL`. Integration role: data-only generation-specific hardware ABI used by `mlxbf_gige_mdio.c`. Study note: field naming mirrors clause-22 packing used by the generic command creator.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_mdio_bf3.h`
Purpose: BF3-specific MDIO gateway/config register definitions. Important symbols: different offsets from BF2, split read-data register, BF3 field masks/shifts. Integration role: BF3 half of the MDIO generation abstraction. Study note: BF3 separates read data from the GW register and has different config register partitioning, so reuse with BF2 assumptions would be incorrect.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_regs.h`
Purpose: shared MMIO register map and bit definitions for BlueField GigE, LLU, and PLU blocks. Important symbols: control/status/IRQ offsets, RX/TX queue registers, MAC filter registers, BF2/BF3 pause counter offsets, SGMII/IPG constants, `MLXBF_GIGE_MMIO_REG_SZ`. Dependencies/integration: consumed everywhere in the driver; effectively the software-visible device ABI. Risks/study notes: several macros depend on a local `priv` symbol (`MLXBF_GIGE_TX_PAUSE_CNT_*`), so they are convenience macros rather than generic constants.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_rx.c`
Purpose: RX-path hardware filter control, queue allocation/teardown, packet polling, and NAPI receive loop. Important symbols: `mlxbf_gige_rx_init()/deinit()`, `mlxbf_gige_rx_packet()`, `mlxbf_gige_poll()`, promisc/multicast/MAC-filter helpers. Dependencies/integration: uses coherent DMA rings plus per-buffer streaming mappings, relies on `valid_polarity` and CQE valid bit toggling, and re-enables RX interrupt readiness in NAPI completion. Risks/study notes: producer/consumer handling is unconventional because hardware exposes `RX_WQE_PI` and `RX_CQE_PACKET_CI`; polarity flips on wrap are easy to reason about incorrectly, and allocation failure during replenish drops progress for that CQE.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_tx.c`
Purpose: TX ring allocation/teardown, ring-availability accounting, completion draining, and packet transmit. Important symbols: `mlxbf_gige_tx_init()/deinit()`, `mlxbf_gige_start_xmit()`, `mlxbf_gige_handle_tx_complete()`, `mlxbf_gige_tx_buffs_avail()`, `mlxbf_gige_update_tx_wqe_next()`. Dependencies/integration: uses coherent TX WQE ring plus streaming DMA mappings for packet buffers, relies on NAPI polling for TX completion because there is no dedicated TX-complete IRQ. Risks/study notes: ring-full logic intentionally leaves one slot empty to disambiguate full vs empty; DMA-page-boundary workaround may copy packets into aligned SKBs, and completion ordering depends on `prev_tx_ci` / `tx_pi` lock discipline.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxfw/Kconfig`
Purpose: build toggle for the common Mellanox firmware flashing library. Important configuration: `CONFIG_MLXFW` selects `XZ_DEC` and `NET_DEVLINK`. Integration role: supplies reusable firmware-update logic to Mellanox device drivers.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxfw/Makefile`
Purpose: object composition for the firmware library. Important configuration: library is built from `mlxfw_fsm.o`, `mlxfw_mfa2_tlv_multi.o`, and `mlxfw_mfa2.o`. Study note: the exposed functionality is mainly FSM orchestration plus MFA2 parsing/decompression.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxfw/mlxfw.h`
Purpose: public interface for the firmware flashing library. Important symbols: `struct mlxfw_dev`, `struct mlxfw_dev_ops`, FSM state/error/reactivate enums, logging helpers, `mlxfw_firmware_flash()`. Dependencies/integration: callers provide device-specific FSM callbacks and a `devlink`; library reports status/errors via devlink and netlink extack. Risks/study notes: the ABI surface is callback-heavy; correctness depends on drivers implementing the FSM contract consistently.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxfw/mlxfw_fsm.c`
Purpose: generic firmware-flash state machine runner over device callbacks and MFA2 components. Important symbols: `mlxfw_fsm_state_wait()`, `mlxfw_fsm_reactivate()`, `mlxfw_flash_component(s)()`, `mlxfw_firmware_flash()`, error-to-errno tables and extack helpers. Dependencies/integration: consumes `mlxfw_dev_ops`, `devlink_flash_update_status_notify()`, and MFA2 component iterators. Risks/study notes: polling-based FSM waits have fixed timeout/interval; component download block size is aligned down to device constraints, and any mid-stream failure cancels the device FSM then releases the handle.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxfw/mlxfw_mfa2.c`
Purpose: parser/validator/decompressor for MFA2 firmware package files and per-device components. Important symbols: fingerprint/magic checks, `mlxfw_mfa2_file_init()`, `mlxfw_mfa2_file_component_count()`, `mlxfw_mfa2_file_component_get()`, XZ decode helpers, device/component TLV validators. Dependencies/integration: uses the TLV helper layers plus kernel XZ decompressor; feeds `mlxfw_fsm.c` with component payloads matched by PSID. Risks/study notes: pointer validation is pervasive and central; component extraction decompresses only the requested compressed-block range, then checks a `#BIN.COMPONENT!#` magic header before exposing bytes.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxfw/mlxfw_mfa2.h`
Purpose: small public header for MFA2 parsing. Important symbols: `struct mlxfw_mfa2_component` and the file/component lifecycle APIs. Integration role: bridge between generic flashing logic and internal MFA2 parser implementation.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxfw/mlxfw_mfa2_file.h`
Purpose: internal parsed-file descriptor and pointer-range helper. Important symbols: `struct mlxfw_mfa2_file`, `mlxfw_mfa2_valid_ptr()`. Risks/study notes: validity check is strict interior-range (`>` / `<`), so callers rely on separate size-aware checks when accessing exact boundaries.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxfw/mlxfw_mfa2_format.h`
Purpose: declarative MFA2 on-disk schema definitions. Important symbols: TLV type enums, compression enum, package/device/component descriptor payload structs, and `MLXFW_MFA2_TLV*` accessor generators. Integration role: defines the firmware package ABI used by the parser and validator.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxfw/mlxfw_mfa2_tlv.h`
Purpose: low-level TLV header and safe payload extraction helpers. Important symbols: `struct mlxfw_mfa2_tlv`, `mlxfw_mfa2_tlv_get()`, `mlxfw_mfa2_tlv_payload_get()`, generated fixed/variable-size accessors. Risks/study notes: type/length validation is centralized here; most higher-level parsing assumes these helpers reject malformed or out-of-range TLVs.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxfw/mlxfw_mfa2_tlv_multi.c`
Purpose: traversal helpers for nested “multi” TLVs. Important symbols: `mlxfw_mfa2_tlv_multi_child()`, `mlxfw_mfa2_tlv_next()`, `mlxfw_mfa2_tlv_advance()`, `mlxfw_mfa2_tlv_multi_child_find()/count()`. Dependencies/integration: used by file validation and PSID/component lookup. Risks/study notes: total-size calculations use netlink alignment rules (`NLA_ALIGN`), so any format misunderstanding here breaks all higher-level parsing.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxfw/mlxfw_mfa2_tlv_multi.h`
Purpose: declarations and iteration macros for TLV/multi-TLV walking. Important symbols: `mlxfw_mfa2_tlv_foreach` and `mlxfw_mfa2_tlv_multi_foreach`. Integration role: gives the rest of the parser its structured traversal idiom; study note: iteration count for multi TLVs is `num_extensions + 1`, reflecting “first child plus extensions”.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/Kconfig`
Purpose: build configuration for mlxsw core, bus frontends, and Spectrum/minimal drivers. Important configuration: `MLXSW_CORE` selects `NET_DEVLINK`, `MLXFW`, `AUXILIARY_BUS`; optional HWMON/THERMAL; PCI/I2C bus layers; Spectrum depends on switchdev/VLAN/tunnel/PTP-related features; minimal depends on I2C. Integration role: exposes the layered architecture of switch core plus transport plus ASIC family drivers.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/Makefile`
Purpose: object composition for mlxsw modules. Important configuration: `mlxsw_core` aggregates core infra and optional hwmon/thermal; separate PCI/I2C bus modules; `mlxsw_spectrum` is a large feature split with optional DCB/PTP; `mlxsw_minimal` is small I2C-only support. Study note: build graph reflects a substantial shared core reused by multiple transports and ASIC generations.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/cmd.h`
Purpose: command-mailbox ABI wrapper for mlxsw firmware commands, with opcode/status enums, helper wrappers, and field accessors generated by `MLXSW_ITEM*` macros. Important symbols: `mlxsw_cmd_exec*()`, mailbox alloc/zero/free helpers, opcode/status stringifiers, and extensive command layouts for QUERY_FW/BOARDINFO/AQ_CAP/MAP_FA/CONFIG_PROFILE/ACCESS_REG/DQ/CQ/EQ flows. Dependencies/integration: this is the central command interface contract between mlxsw core and firmware, consumed by transport-specific command execution. Risks/study notes: mailbox field definitions are effectively firmware ABI documentation; a likely notable issue in the visible snippet is `__mlxsw_cmd_query_dq()` calling `MLXSW_CMD_OPCODE_2ERR_DQ` instead of `MLXSW_CMD_OPCODE_QUERY_DQ`, which is worth verifying against surrounding code.
