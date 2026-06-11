## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_minidump.c`
- Purpose: implements firmware/minidump template handling and dump capture for QLogic `qlcnic` 82xx/83xx devices. It parses packed template entries, dispatches per-opcode dump handlers, fetches templates from firmware or flash, validates checksum, and captures dump payloads into `fw_dump->data`.
- Important symbols: packed template/layout types (`qlcnic_dump_entry`, `qlcnic_common_entry_hdr`, `__crb/__ctrl/__cache/__mem/...`), opcode enum `qlcnic_minidump_opcode`, handler tables `qlcnic_fw_dump_ops` and `qlcnic_83xx_fw_dump_ops`, template helpers (`qlcnic_*_cache_tmpl_hdr_values`, `qlcnic_*_get_saved_state`, `qlcnic_*_get_cap_size`), and capture entrypoints `qlcnic_fw_cmd_get_minidump_temp()`, `qlcnic_dump_fw()`, `qlcnic_83xx_get_minidump_template()`.
- Dependencies: heavily relies on low-level register/flash/DMA helpers from `qlcnic.h`, `qlcnic_hw.h`, and `qlcnic_83xx_hw.h` such as `qlcnic_ind_rd/wr`, mailbox commands, flash lock/read APIs, `dma_alloc_coherent`, and adapter state in `struct qlcnic_adapter` / `struct qlcnic_fw_dump`.
- Integration role: this is the driver’s crash/diagnostic data path. Firmware exposes a template; this file turns that template into ordered hardware reads/writes and emits a uevent (`FW_DUMP=<netdev>`) when capture completes.
- Risks: several handlers return `u32` but use negative errno returns (`-EINVAL`, `-EIO`), so failure is signaled indirectly via size mismatch and skip logic; `qlcnic_dump_ctrl()` keeps `timeout` outside per-op iterations, so repeated poll ops can inherit previous wait count; `qlcnic_read_memory_test_agent()` does `ret += 16` instead of `*ret += 16`, which looks like a pointer-arithmetic bug but currently has no useful effect because success returns `mem->size`; flash/DMA fallback paths depend on template version bits and saved-state indices being correct.
- Study notes: the template format is hardware ABI-like and endian-sensitive; `cap_mask` controls which entry classes are captured; 83xx adds poll/mux2/pollrdmwr opcodes and optional PEX DMA reads, while 82xx relies on test-agent memory reads and explicit flash locking.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_sriov.h`
- Purpose: shared SR-IOV/back-channel interface for `qlcnic` 83xx PF/VF support.
- Important symbols: back-channel message ABI types `qlcnic_bc_hdr` and `qlcnic_bc_payload`; transaction state structs `qlcnic_bc_trans`, `qlcnic_trans_list`; VF/PF state containers `qlcnic_vf_info`, `qlcnic_back_channel`, `qlcnic_sriov`, `qlcnic_vport`, `qlcnic_resources`; enums for back-channel commands, transaction states, VF states, and VLAN modes.
- Dependencies: includes `linux/pci.h`, `linux/types.h`, and core driver definitions from `qlcnic.h`. Endian-dependent bitfield layout in `qlcnic_bc_hdr` is part of the wire format between PF and VF.
- Integration role: acts as the common contract for `qlcnic_sriov_common.c` and `qlcnic_sriov_pf.c`, plus any core driver code that needs SR-IOV setup, VF management, or mailbox/back-channel entrypoints.
- Risks: `qlcnic_bc_hdr` uses C bitfields inside an endian split struct, so compiler/layout assumptions matter; most state is mutable and concurrency-heavy (`work_struct`, `completion`, spinlocks, mutexes), so callers must respect locking rules from the `.c` files.
- Study notes: `qlcnic_sriov_enable_check()` is the main cheap gate; the `#ifdef CONFIG_QLCNIC_SRIOV` block cleanly stubs PF-only helpers when SR-IOV is disabled at build time.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_sriov_common.c`
- Purpose: implements the shared SR-IOV runtime for both VF and PF sides: back-channel transaction transport, VF initialization, async mailbox forwarding, VLAN ACL handling, and VF IDC/reset polling.
- Important symbols: VF hardware/nic ops tables (`qlcnic_sriov_vf_hw_ops`, `qlcnic_sriov_vf_ops`), back-channel mailbox metadata `qlcnic_sriov_bc_mbx_tbl`, init/cleanup entrypoints (`qlcnic_sriov_init`, `qlcnic_sriov_cleanup`, `qlcnic_sriov_vf_init`, `qlcnic_sriov_vf_set_ops`, `qlcnic_sriov_vf_register_map`), transaction machinery (`qlcnic_sriov_prepare_bc_hdr`, `qlcnic_sriov_send_bc_cmd`, `__qlcnic_sriov_issue_cmd`, `qlcnic_sriov_handle_bc_event`), and guest-VLAN helpers.
- Dependencies: depends on 83xx hardware/mailbox helpers from `qlcnic_83xx_hw.h` plus the SR-IOV ABI/types from `qlcnic_sriov.h`. Uses Linux workqueues, completions, list/spinlock primitives, netdev multicast helpers, and PCI SR-IOV config accessors.
- Integration role: this is the transport/control plane glue that lets a VF present normal `qlcnic` mailbox operations while actually tunneling many requests over the PF-managed back channel.
- Risks: `trans_counter` increment in `__qlcnic_sriov_issue_cmd()` is not visibly serialized; `qlcnic_sriov_cleanup_async_list()` frees queued async commands without calling `qlcnic_free_mbx_args()`, so unprocessed async mailbox argument buffers may leak; the state machine is spread across workqueue callbacks and bitflags, so missed completions or wrong state bits can deadlock command flow; `qlcnic_sriov_schedule_bc_cmd()` ignores its `func` argument and always queues `vf->trans_work`, so the signature is more generic than the implementation.
- Study notes: there are two back-channel message classes: driver-private BC commands (`QLC_BC_CMD`) and tunneled firmware mailbox commands; multi-fragment payload support is explicit and driven by `QLC_BC_PAYLOAD_SZ`; VF liveness/reset recovery is polled through IDC states rather than relying purely on interrupts.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_sriov_pf.c`
- Purpose: PF-side SR-IOV policy and enforcement layer. It provisions per-VF vports/resources, validates or rewrites tunneled VF mailbox commands, handles FLR/soft-FLR, and exposes PF netdev ops for setting VF MAC/VLAN/rate/spoof-check.
- Important symbols: PF command handler tables `qlcnic_pf_bc_cmd_hdlr`, `qlcnic_pf_fw_cmd_hdlr`, passthrough command list `qlcnic_pf_passthru_supp_cmds`; provisioning helpers such as `qlcnic_sriov_pf_init()`, `qlcnic_pci_sriov_configure()`, `qlcnic_sriov_pf_cal_res_limit()`, `qlcnic_sriov_pf_config_vport()`, `qlcnic_sriov_pf_cfg_eswitch()`, and command validators for RX/TX ctx, MTU, RSS, interrupt coalescing, MAC/VLAN, link events.
- Dependencies: builds on the common back-channel machinery and core firmware mailbox APIs. It also depends on PF privilege checks/macros from `qlcnic.h` and standard netdev SR-IOV admin interfaces (`ndo_set_vf_mac`, `ndo_set_vf_vlan`, etc.).
- Integration role: central PF mediation point. VFs do not talk directly to privileged firmware operations; this file decides what gets passed through, what gets rewritten with PF-owned vport handles, and what is rejected.
- Risks: several code paths clear `vf->sriov_vlans` with `memset()` but do not reset `vf->num_vlan` (`set_vf_vlan`, channel term, FLR paths), so “any VLAN configured” state can become stale; many admin changes are only allowed while VF driver is down, so orchestration depends on correct `QLC_BC_VF_STATE` tracking; error reporting often returns generic `-EIO` after detailed validation failures, which can hide the real cause from callers.
- Study notes: command mediation is conservative and context-aware: PF injects vport handles into mailbox words, constrains MTU/coalescing/RSS to PF-provisioned limits, and manages the VF’s default MAC across guest VLAN transitions.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_sysfs.c`
- Purpose: sysfs diagnostics and management surface for `qlcnic`, including bridged mode, diag mode, beacon/LED control, raw CRB/memory access, eswitch/NPAR/port-mirroring config, flash access on 83xx, and optional hwmon temperature reporting.
- Important symbols: attribute handlers for `bridged_mode`, `diag_mode`, `beacon`, binary attrs `crb`, `mem`, `npar_config`, `pci_config`, `port_stats`, `esw_stats`, `esw_config`, `pm_config`, `flash`; lifecycle helpers `qlcnic_create_sysfs_entries()`, `qlcnic_82xx_add_sysfs()`, `qlcnic_83xx_add_sysfs()`, and hwmon helpers guarded by `CONFIG_QLCNIC_HWMON`.
- Dependencies: uses core driver ops for LED/diag/eswitch/NPAR/flash actions plus Linux sysfs, hwmon, DMA, and endian-swapping helpers. Many operations are gated by device mode, capability bits, or `QLCNIC_DIAG_ENABLED`.
- Integration role: user-visible admin/debug interface. It exposes low-level firmware and switch controls that are not part of normal netdev operations.
- Risks: `qlcnic_83xx_store_beacon()` returns `len` even if LED configuration failed, so userspace may see false success; `qlcnic_83xx_sysfs_flash_write_handler()` uses a `static int flash_mode`, which is global shared state across devices/calls and is race-prone; `qlcnic_83xx_sysfs_flash_bulk_write()` only iterates `count / QLC_83XX_FLASH_WRITE_MAX`, so a non-multiple remainder is silently not written.
- Study notes: raw CRB and 2M memory access are deliberately locked behind `diag_mode`; binary config handlers expect packed struct arrays and explicitly swap 32-bit words for host endianness before/after firmware-facing data.

## `sources/bpf-next/drivers/net/ethernet/qualcomm/Kconfig`
- Purpose: top-level Kconfig menu for Qualcomm Ethernet drivers.
- Important symbols/config: `NET_VENDOR_QUALCOMM` vendor menu, feature toggles `QCA7000`, `QCA7000_SPI`, `QCA7000_UART`, `QCOM_EMAC`, `QCOM_PPE`, and nested `source "drivers/net/ethernet/qualcomm/rmnet/Kconfig"`.
- Dependencies: hardware/firmware prerequisites are encoded in `depends on` and `select` clauses, e.g. `SPI_MASTER && OF` for `QCA7000_SPI`, `HAS_DMA && HAS_IOMEM` for `QCOM_EMAC`, and `COMMON_CLK && OF` plus `ARCH_QCOM || COMPILE_TEST` for `QCOM_PPE`.
- Integration role: build-time entry point controlling which Qualcomm Ethernet subdrivers appear in the kernel configuration and what helper subsystems they pull in.
- Risks: `QCOM_EMAC` is `obj-y += emac/` in the Makefile, so the subdir is always entered, but the actual object only builds when `CONFIG_QCOM_EMAC` is set; this is normal Kbuild behavior, not a bug.
- Study notes: the help text is descriptive enough to infer the intended hardware scope: QCA7000 SPI/UART are protocol transports, while `QCOM_EMAC` and `QCOM_PPE` are full MAC/switch-class drivers.

## `sources/bpf-next/drivers/net/ethernet/qualcomm/Makefile`
- Purpose: Kbuild wiring for Qualcomm Ethernet drivers.
- Important symbols/config: `obj-$(CONFIG_QCA7000)` for shared common object, composed modules `qcaspi-objs` and `qcauart-objs`, always-entered `emac/` subdir via `obj-y += emac/`, optional `ppe/` and `rmnet/` subdirs.
- Dependencies: directly mirrors the Kconfig options in the same directory; object composition shows how protocol-specific frontends reuse `qca_7k_common.o`.
- Integration role: determines which Qualcomm driver objects are compiled and how multi-object modules are linked.
- Risks: none visible beyond standard Kbuild coupling to Kconfig.
- Study notes: `emac/` is unconditional at the directory level because the subdir Makefile does its own `CONFIG_QCOM_EMAC` gating.

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/Makefile`
- Purpose: Kbuild manifest for the Qualcomm EMAC driver.
- Important symbols/config: `obj-$(CONFIG_QCOM_EMAC) += qcom-emac.o` and the object list `qcom-emac-objs := emac.o emac-mac.o emac-phy.o emac-sgmii.o emac-ethtool.o emac-sgmii-fsm9900.o emac-sgmii-qdf2432.o emac-sgmii-qdf2400.o`.
- Dependencies: ties the core driver, MAC/PHY layers, ethtool support, and SoC-specific SGMII implementations into one module/built-in object.
- Integration role: shows the internal split of the EMAC driver and where the files in this manifest sit within that composition.
- Risks: platform-specific SGMII support is statically linked into the same driver object, so probe-time discrimination must happen in source not here.
- Study notes: useful roadmap file for navigating the EMAC implementation: `emac-mac.*` is data path, `emac-phy.*` is MDIO/PHY hookup, `emac-ethtool.c` is management surface.

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-ethtool.c`
- Purpose: ethtool operations for Qualcomm EMAC: stats, pause config, ring sizes, register dump, logging level, and one private flag.
- Important symbols: stat name table `emac_ethtool_stat_strings`, `EMAC_STATS_LEN`, register snapshot list `emac_regs[]`, private flag `EMAC_PRIV_ENABLE_SINGLE_PAUSE`, and exported `emac_set_ethtool_ops()`.
- Dependencies: uses `struct emac_adapter` fields from `emac.h`, PHY helpers from `<linux/phy.h>`, and standard ethtool APIs. Reinit paths call `emac_reinit_locked()` when settings affect live hardware.
- Integration role: user-space tuning/inspection hook for the EMAC driver; it exposes runtime knobs that map directly to adapter state consumed by `emac-mac.c`.
- Risks: `emac_get_ethtool_stats()` does `memcpy(data, &adpt->stats, EMAC_STATS_LEN * sizeof(u64))`, so it assumes the first part of `adpt->stats` is a contiguous `u64` array matching `emac_ethtool_stat_strings`; any future struct layout drift would silently corrupt the stat mapping.
- Study notes: the only private flag toggles the single-pause-frame workaround described in MAC code comments; ringparam setters clamp within hardware min/max and force a full reinit if the interface is up.

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-mac.c`
- Purpose: core EMAC MAC/DMA datapath implementation: MAC register programming, ring allocation, RX/TX descriptor handling, PHY link bring-up/down, checksum/TSO setup, and queue processing.
- Important symbols: extensive register bit macros for MAC, RX/TX queue, DMA, mailbox, and descriptor handling; ring helpers like `EMAC_RRD/RFD/TPD`; major entrypoints `emac_mac_up()`, `emac_mac_down()`, `emac_mac_reset()`, `emac_mac_rx_tx_rings_alloc_all()`, `emac_mac_rx_process()`, `emac_mac_tx_buf_send()`, and multicast/hash helpers.
- Dependencies: relies on `emac-mac.h` descriptor ABI, adapter definitions in `emac.h`, SGMII callbacks in `emac-sgmii.h`, Linux PHY/NAPI/DMA/SKB APIs, and generic checksum/GSO helpers.
- Integration role: this is the main hardware-facing data path. Upper layers set adapter policy; this file turns it into descriptor rings, MMIO writes, and packet movement.
- Risks: RX path explicitly does not support `RRD_NOR() != 1` and logs/bails on multi-RFD frames; receive refill stops silently on allocation/DMA-map failure, which can starve the ring under memory pressure; TSO/checksum handling has hardware-specific special cases, especially IPv6 LSOv2; flow-control behavior is nuanced enough to warrant the separate ethtool private flag.
- Study notes: ring memory is allocated as one coherent DMA block then partitioned by `ring_header->used`; RX error filtering intentionally ignores the summary bit and instead masks specific error flags because of a documented hardware false-positive on fragmented UDP/TCP packets with DF set; transmit queue stop/wake thresholds are based on “enough descriptors for a worst-case skb”.

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-mac.h`
- Purpose: descriptor/ring ABI and MAC-layer public interface for the EMAC driver.
- Important symbols: register offsets for EMAC wrapper CSR/timestamp registers, DMA-order enums, descriptor bitfield access macros `BITS_GET/BITS_SET`, hardware descriptor structs `emac_rrd` and `emac_tpd`, ring/container structs (`emac_ring_header`, `emac_buffer`, `emac_rfd_ring`, `emac_rrd_ring`, `emac_rx_queue`, `emac_tpd_ring`, `emac_tx_queue`), and exported MAC-layer function prototypes.
- Dependencies: expects Linux endian helpers and core networking types via including translation unit headers; the macros encode the hardware descriptor format in little-endian `u32` words.
- Integration role: shared contract between `emac-mac.c` and the rest of the EMAC driver. It defines the in-memory descriptor layout used for DMA with the device.
- Risks: descriptor field macros are the effective hardware ABI; changes here must stay aligned with silicon documentation. `TPD_BUFFER_ADDR_H_SET()` notes an assumption that timestamping is never enabled, so upper address bits are repurposed under that constraint.
- Study notes: `RRD_UPDT` is the ownership/valid bit for RX completion; many queue indices are software-maintained mirrors of mailbox/MMIO indices, making this header a good map of the ring state model.

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-phy.c`
- Purpose: MDIO bus implementation and external PHY discovery/attachment for EMAC.
- Important symbols: MDIO register offsets/macros (`EMAC_MDIO_CTRL`, `EMAC_PHY_STS`, `MDIO_*`, `PHY_ADDR_*`), low-level bus ops `emac_mdio_read()` / `emac_mdio_write()`, and public setup function `emac_phy_config()`.
- Dependencies: Linux MDIO/PHY/of/acpi/iopoll APIs and `struct emac_adapter` from `emac.h`. Uses `readl_poll_timeout()` to wait for MDIO command completion.
- Integration role: probe-time PHY layer hookup. It instantiates and registers an MDIO bus, then resolves a PHY either from ACPI properties or DT `phy-handle`.
- Risks: only clause-22-style 5-bit register addressing is visible here; no clause-45 path is implemented. ACPI flow manually `get_device()`s the PHY device to match DT’s refcount behavior, so teardown code elsewhere must drop that reference correctly.
- Study notes: ACPI path falls back to `phy_find_first()` if no `phy-channel` property exists, assuming a single-PHY bus; DT path uses `of_mdiobus_register()` plus `of_phy_find_device()`.

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-phy.h`
- Purpose: tiny public header for the EMAC PHY setup routine.
- Important symbols: forward declaration `struct emac_adapter;` and prototype `int emac_phy_config(struct platform_device *pdev, struct emac_adapter *adpt);`.
- Dependencies: intentionally minimal; it lets the core driver call PHY setup without importing MDIO implementation details.
- Integration role: boundary between generic EMAC driver code and `emac-phy.c`.
- Risks: none visible.
- Study notes: this header is purely declarative; the meaningful behavior is all in `emac-phy.c`.
