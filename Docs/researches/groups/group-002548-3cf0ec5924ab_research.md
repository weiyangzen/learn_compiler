## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_mcu.c`
- Purpose: implements WO MCU messaging and firmware boot for MediaTek WED, including request/response SKB handling, unsolicited event dispatch, reserved-memory firmware placement, and boot release.
- Important symbols/configuration: `mem_region[]` names reserved-memory regions (`wo-emi`, `wo-ilm`, `wo-data`, `wo-boot`); `mtk_wed_mcu_send_msg()` serializes requests with per-message sequence IDs; `MTK_WED_DUMMY_CR_FWDL` is used as a firmware-download progress/ready scratch register; firmware choice is keyed by `hw->version`, DT compatibility, and WED index.
- Dependencies/integration: depends on `mtk_wed_wo_queue_tx_skb()` from `mtk_wed_wo.c`, protocol/layout definitions from `mtk_wed_wo.h`, register macros from `mtk_wed_regs.h`, Linux firmware API, reserved-memory DT helpers, and a WLAN callback `update_wo_rx_stats`.
- Risks/study notes: `mem_region` is file-global mutable state, so per-device lifetime/reuse is worth checking; firmware parsing trusts trailer/region metadata and only lightly validates lengths; response matching only checks sequence number, not command/status semantics beyond special cases; timeout is hard-coded to `20 * HZ` with a `TODO`.

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_ops.c`
- Purpose: exports the global WED operations hook.
- Important symbols/configuration: `const struct mtk_wed_ops __rcu *mtk_soc_wed_ops;` plus `EXPORT_SYMBOL_GPL`.
- Dependencies/integration: this is the cross-module registration point used by other MediaTek WED pieces through the public `linux/soc/mediatek/mtk_wed.h` interface.
- Risks/study notes: no helper wrappers are provided here, so synchronization and publication discipline are enforced entirely by readers/writers elsewhere.

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_regs.h`
- Purpose: central register map and descriptor-layout header for MediaTek WED/WDMA/WPDMA/WO/RRO blocks.
- Important symbols/configuration: defines packed DMA descriptor `struct mtk_wdma_desc`; exposes hundreds of register offsets and bitfields such as `MTK_WED_RESET`, `MTK_WED_CTRL`, queue/ring register families, interrupt masks, and RRO/AMSDU control fields.
- Dependencies/integration: consumed by both WO firmware/bootstrap logic and the wider WED datapath; these macros are effectively the hardware ABI for MMIO programming.
- Risks/study notes: duplicate macro names exist in the file (`MTK_WED_PCIE_CFG_BASE`, some RX BM fields), which is legal at preprocess time if identical but makes audits harder; packed/aligned descriptor definitions are ABI-sensitive and should be checked carefully against device manuals.

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_wo.c`
- Purpose: implements the WO side transport over CCIF: MMIO/regmap accessors, IRQ/tasklet handling, TX/RX descriptor rings, DMA buffer lifecycle, and top-level WO hardware init/deinit.
- Important symbols/configuration: `mtk_wed_wo_queue_alloc/refill/reset/free`, `mtk_wed_wo_queue_tx_skb()`, `mtk_wed_wo_rx_run_queue()`, `mtk_wed_wo_irq_tasklet()`, `mtk_wed_wo_hardware_init()`, and `mtk_wed_wo_init()`.
- Dependencies/integration: uses protocol validation and MCU event handlers from `mtk_wed_wo.h`/`mtk_wed_mcu.c`; consumes CCIF register definitions from `mtk_wed_wo.h`; allocates coherent descriptors and page-frag payload buffers for firmware messaging.
- Risks/study notes: exception handling is stubbed (`mtk_wed_wo_exception_init()` returns 0, no visible exception-IRQ processing beyond masking); correctness depends on DMA_DONE ownership bits and ring index discipline; the parsed DT node from `of_parse_phandle()` is only put on error paths in visible code, which is worth verifying.

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_wo.h`
- Purpose: shared WO protocol/header definitions, firmware trailer formats, queue structs, CCIF register definitions, and exported function prototypes.
- Important symbols/configuration: `struct mtk_wed_mcu_hdr`, `struct mtk_wed_fw_region`, `struct mtk_wed_fw_trailer`, `struct mtk_wed_wo_queue_desc`, `struct mtk_wed_wo`, firmware filenames, ring sizing (`MTK_WED_WO_RING_SIZE`, `MTK_WED_WO_CMD_LEN`), and CCIF interrupt/channel constants.
- Dependencies/integration: this header is the ABI boundary between `mtk_wed_mcu.c`, `mtk_wed_wo.c`, and the rest of the MediaTek WED stack.
- Risks/study notes: packed/endian-marked structs are firmware-facing and must stay layout-stable; `mtk_wed_mcu_check_msg()` only validates `version == 0` and exact packet length, so higher-level command/status validation happens elsewhere; fixed command length and ring size are part of the firmware contract.

## `sources/bpf-next/drivers/net/ethernet/mellanox/Kconfig`
- Purpose: top-level Kconfig menu gate for Mellanox Ethernet drivers.
- Important symbols/configuration: `NET_VENDOR_MELLANOX` defaults to `y`, depends on `PCI || I2C`, and conditionally includes `mlx4`, `mlx5`, `mlxsw`, `mlxfw`, and `mlxbf_gige` subtrees.
- Dependencies/integration: purely build/config plumbing; it does not enable any specific driver by itself.
- Risks/study notes: saying `N` here only hides the subtree questions; actual build selection still happens in the sourced child Kconfig files.

## `sources/bpf-next/drivers/net/ethernet/mellanox/Makefile`
- Purpose: top-level build manifest for Mellanox Ethernet drivers.
- Important symbols/configuration: conditionally descends into `mlx4/`, `mlx5/core/`, `mlxsw/`, `mlxfw/`, and `mlxbf_gige/` based on their config symbols.
- Dependencies/integration: mirrors the Kconfig subtree layout.
- Risks/study notes: no logic beyond object-directory selection.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/Kconfig`
- Purpose: configuration surface for the mlx4 core and Ethernet driver.
- Important symbols/configuration: `MLX4_EN` is the visible Ethernet tristate; `MLX4_CORE` is a hidden tristate selected by `MLX4_EN`; optional `MLX4_EN_DCB`, `MLX4_DEBUG`, and `MLX4_CORE_GEN2` extend behavior.
- Dependencies/integration: `MLX4_EN` depends on `PCI`, `NETDEVICES`, `ETHERNET`, `INET`, and `PTP_1588_CLOCK_OPTIONAL`; `MLX4_CORE` selects `AUXILIARY_BUS` and `NET_DEVLINK`.
- Risks/study notes: debug and legacy-gen2 support are on by default when visible, so resulting binaries may include broader compatibility and logging than a minimal build.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/Makefile`
- Purpose: object list for mlx4 core and Ethernet modules.
- Important symbols/configuration: `mlx4_core-y` aggregates core transport/resource/error files; `mlx4_en-y` aggregates Ethernet datapath/control files; `en_dcb_nl.o` is added only with `CONFIG_MLX4_EN_DCB`.
- Dependencies/integration: shows that Ethernet support builds on top of the shared `mlx4_core.o`.
- Risks/study notes: build composition makes `cmd.o`, `cq.o`, `alloc.o`, `catas.o`, and `crdump.o` core infrastructure shared across mlx4 consumers.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/alloc.c`
- Purpose: foundational resource management for mlx4: bitmap allocators, zone allocators, DMA/coherent queue buffers, doorbell pages, and generic HW queue resource bundles.
- Important symbols/configuration: `mlx4_bitmap_*`, zone allocator APIs (`mlx4_zone_allocator_create`, `mlx4_zone_add_one`, `mlx4_zone_alloc_entries`, `mlx4_zone_free_entries_unique`), buffer helpers (`mlx4_buf_alloc/free`), doorbell allocators (`mlx4_db_alloc/free`), and `mlx4_alloc_hwq_res/free_hwq_res`.
- Dependencies/integration: used by higher-level objects such as CQs and likely QPs/EQs; depends on `mlx4.h`, Linux bitmap/list/locking APIs, and DMA-coherent allocation.
- Risks/study notes: many APIs use `u32` plus `(u32)-1` as a sentinel, so callers must compare correctly; zone-allocation policy is priority/flag driven and subtle; direct-buffer allocation adjusts `page_shift` based on DMA alignment, which is easy to misread during debugging.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/catas.c`
- Purpose: catastrophic/internal-error detection and reset handling for mlx4 devices.
- Important symbols/configuration: poll interval `MLX4_CATAS_POLL_INTERVAL`, module parameter `internal_err_reset`, reset helpers for PF/VF (`mlx4_reset_master`, `mlx4_reset_slave`), `mlx4_enter_error_state()`, timer callback `poll_catas()`, and single-thread workqueue setup in `mlx4_catas_init()`.
- Dependencies/integration: uses PCI config/MMIO access, command-reset helpers, crash-dump collection (`mlx4_crdump_collect()`), devlink restart flow, and completion wakeups for in-flight commands.
- Risks/study notes: the visible path intentionally `BUG_ON(1)` if reset fails while PCI is still online; detection is polling-based, so response is not immediate; slave reset depends on comm-channel bit synchronization and capability flags.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/cmd.c`
- Purpose: central mlx4 control plane for firmware/HCR commands, PF/VF communication channel handling, mailbox management, event-vs-poll command modes, and a large amount of SR-IOV VF admin policy.
- Important symbols/configuration: command status mappings, `struct mlx4_cmd_context`, `__mlx4_cmd()`, `mlx4_cmd_use_events()/mlx4_cmd_use_polling()`, comm-channel helpers (`mlx4_comm_cmd*`, `mlx4_master_comm_channel`, `mlx4_master_process_vhcr`), mailbox alloc/free, multi-function init/cleanup, and VF configuration entry points (`mlx4_set_vf_mac/vlan/rate/spoofchk/link_state`, stats, SMI control).
- Dependencies/integration: touches nearly every core subsystem via `mlx4.h`, `fw.h`, `fw_qos.h`, RDMA MAD structures, PCI BAR mappings, workqueues, and persistent device state; other files in this subset call into it for resource allocation and command submission.
- Risks/study notes: this file multiplexes low-level transport, virtualization protocol, and policy, so bugs can affect both PF stability and VF isolation; many paths pivot on `MLX4_DEVICE_STATE_INTERNAL_ERROR`; the slave comm-channel protocol is a strict command/toggle state machine, and timeout/error handling escalates into device reset.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/cq.c`
- Purpose: generic completion queue management for mlx4, including HW allocation, command programming, interrupt/tasklet completion dispatch, resize/moderation, and teardown.
- Important symbols/configuration: `mlx4_cq_tasklet_cb()`, `mlx4_cq_completion()`, `mlx4_cq_event()`, `mlx4_cq_alloc/free()`, `mlx4_cq_modify()`, `mlx4_cq_resize()`, and CQ table init/cleanup.
- Dependencies/integration: relies on `mlx4_cmd*` APIs, ICM/table/bitmap allocators, EQ metadata, and exported queue-resource helpers from `alloc.c`; Ethernet code in `en_cq.c` wraps these APIs.
- Risks/study notes: CQ free waits on refcounted tasklet users after `synchronize_irq()`, so ordering is critical; tasklet processing is time-sliced to 2 ms and reschedules leftovers; user/kernel CQ initialization to `0xcc` is firmware-visible behavior, not just a debug fill.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/crdump.c`
- Purpose: devlink-backed crash dump collection for mlx4 firmware failures, covering full CR space and a small FW health buffer.
- Important symbols/configuration: region names `cr-space` and `fw-health`, snapshot regions created in `mlx4_crdump_init()`, collection entry point `mlx4_crdump_collect()`, and the CR filter/volatile-access toggles in `crdump_enable_crspace_access()` / `crdump_disable_crspace_access()`.
- Dependencies/integration: uses devlink region APIs, PCI BAR0 sizing/mapping, and `dev->caps.health_buffer_addrs`; `catas.c` calls collection during PF error handling.
- Risks/study notes: `snapshot_enable` defaults to false, so collection is opt-in; the static global `crdump_enbale_bit_set` is per-file rather than per-device; collecting CR space reads the entire BAR0 into memory, which is expensive and hardware-sensitive.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_clock.c`
- Purpose: mlx4 Ethernet PTP/PHC support and CQE timestamp conversion.
- Important symbols/configuration: raw clock reader `mlx4_en_read_clock()`, CQE timestamp parser `mlx4_en_get_cqe_ts()`, timecounter conversion helpers, PHC ops (`mlx4_en_phc_adjfine/adjtime/gettime/settime`), overflow maintenance `mlx4_en_ptp_overflow_check()`, and initialization/removal in `mlx4_en_init_timestamp()` / `mlx4_en_remove_timestamp()`.
- Dependencies/integration: builds on Linux `cyclecounter`, `timecounter`, `ptp_clock`, and device-provided `mlx4_read_clock()`; consumed by Ethernet RX/TX timestamping logic.
- Risks/study notes: correctness depends on callers periodically invoking the overflow check; the CQE timestamp carry logic (`timestamp_hi + !lo`) is easy to miss during audit; one `mlx4_en_dev` shares the PHC across ports.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_cq.c`
- Purpose: Ethernet-specific CQ wrapper layer that allocates HW queue resources, binds generic mlx4 CQs to RX/TX/XDP rings, and wires in NAPI and IRQ affinity.
- Important symbols/configuration: `mlx4_en_create_cq()`, `mlx4_en_activate_cq()`, `mlx4_en_deactivate_cq()`, `mlx4_en_destroy_cq()`, `mlx4_en_set_cq_moder()`, and `mlx4_en_arm_cq()`.
- Dependencies/integration: uses `mlx4_alloc_hwq_res()` from `alloc.c`, generic CQ APIs from `cq.c`, EQ assignment helpers, and netdev NAPI helpers; RX CQs may dynamically acquire EQ vectors, TX CQs reuse RX vectoring.
- Risks/study notes: CQ vector `num_comp_vectors` is used as an invalid/sentinel value before assignment; RX and TX timestamp enablement is derived from `hwtstamp_config`; NUMA node is temporarily overridden around HWQ allocation, so locality and restoration matter.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_dcb_nl.c`
- Purpose: DCB netlink control plane for mlx4 Ethernet, covering CEE/IEEE ETS, PFC, app priority, max-rate scheduling, and QCN.
- Important symbols/configuration: exported ops tables `mlx4_en_dcbnl_ops` and `mlx4_en_dcbnl_pfc_ops`; validation/config helpers `mlx4_en_ets_validate()` and `mlx4_en_config_port_scheduler()`; QCN mailbox layout structs and `ieee_getqcn/setqcn/getqcnstats` handlers.
- Dependencies/integration: consumes `dcbnl`, `fw_qos.h`, and firmware command helpers such as `mlx4_SET_PORT_general`, `mlx4_SET_PORT_PRIO2TC`, `mlx4_SET_PORT_SCHEDULER`, and congestion-control opcodes.
- Risks/study notes: many operations are gated by capability bits and current DCBX mode; driver state is mirrored in `priv->cee_config`, `priv->ets`, `priv->maxrate`, and `priv->cndd_state`; scheduler/QCN programming loops per traffic class and assumes exact firmware mailbox field semantics.
