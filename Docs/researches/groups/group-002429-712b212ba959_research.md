## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/sge.h`
- Purpose: public interface for the T1 `sge` block, which appears to own DMA queue setup, RX/TX entry points, interrupt handling, NAPI polling, VLAN feature toggling, per-port stats, and scheduler parameter updates.
- Important symbols: `struct sge_intr_counts` tracks error/pressure conditions like RX drops, response queue overflow, freelist starvation, oversized packets, and per-command-queue fullness/restarts. `struct sge_port_stats` tracks checksum/VLAN/TSO related offload counters.
- API surface: lifecycle (`t1_sge_create/configure/destroy/start/stop`), interrupt path (`t1_interrupt`, `t1_interrupt_thread`, `t1_sge_intr_*`, `t1_sge_intr_error_handler`), data path (`t1_poll`, `t1_start_xmit`), stats readers, and `t1_sched_update_parms`.
- Dependencies: Linux net core types (`sk_buff`, `net_device`, `napi_struct`, `netdev_features_t`), IRQ API, and Chelsio-local `adapter`, `sge_params`, `sge`.
- Integration role: central abstraction boundary between higher driver logic and queue/DMA engine implementation.
- Risks/study notes: no structure definition for `struct sge` here, so ownership/locking rules are opaque; the counters distinguish fatal vs. recoverable cases, which is a useful map for later interrupt-path study.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/subr.c`
- Purpose: T1 shared hardware support layer for TPI register access, MDIO access through Elmer0, board identification, VPD/EEPROM reads, link bring-up, interrupt routing, and module initialization/teardown.
- Important symbols/configuration: `t1_wait_op_done()` is the generic poll-with-timeout primitive; `__t1_tpi_read/write` and locked wrappers serialize TPI accesses with `adapter->tpi_lock`; `mi1_mdio_ops` vs `mi1_mdio_ext_ops` split clause 22 and clause 45 style MDIO access; `t1_board[]` is the board capability table; `t1_pci_tbl[]` maps PCI IDs to board table indices.
- Dependencies: `common.h`, `elmer0.h`, `regs.h`, `gmac.h`, `cphy.h`, `sge.h`, `tp.h`, `espi.h`; uses PCI config space, MMIO, per-port `mac`/`phy` ops, and board-specific register constants.
- Integration role: this is the glue that connects low-level hardware blocks into a coherent adapter instance. `t1_init_sw_modules()` constructs SGE/ESPI/TP, resets board-side MAC/PHY, instantiates per-port MAC/PHY objects, loads MAC addresses, initializes link config, and clears interrupts. `t1_interrupts_enable/disable/clear()` coordinate all sub-blocks.
- Risks: many flows assume synchronous MMIO side effects and fixed delays (`udelay`, `msleep`); TPI/MDIO helpers often ignore return values from lower-level operations after issuing them; board-specific switch logic is compile-time gated and easy to regress if board tables and interrupt cases diverge.
- Study notes: `t1_link_start()` is the key policy function for requested/autonegotiated link settings; `asic_slow_intr()` shows the split between fast IRQ masking/ack and deferred threaded handling for external interrupts; VPD MAC assignment increments only the last byte from `mac_base_address`, so multi-port assumptions are minimal and explicit.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/suni1x10gexp_regs.h`
- Purpose: pure register/bitfield definition header for the PMC/Sierra PM3393 S/UNI-1x10GE-XP MAC/PHY block.
- Important symbols/configuration: dense register map constants for MDIO, RXXG/TXXG, XAUI/XRF/XTEF, OAM, MSTAT counters, PL4, IFLX/EFLX, plus helper macros for indexed filter/counter address calculation and generic bit-mask helpers.
- Dependencies: none beyond preprocessor use; intended to be consumed by MAC/PHY driver code touching this device.
- Integration role: hardware ABI definition for any PM3393-facing code. The indexed address macros (`mSUNI1x10GEXP_REG_*`) reduce hardcoded arithmetic in users.
- Risks: header is manually expanded and very large, so typo risk is real; a few names look inconsistent (`ERR_FILTERRE`, `RXOAM_FX_VAl`, mixed casing, `0x02041` comment typo), which matters if code later depends on naming consistency rather than numeric values.
- Study notes: the file encodes major hardware subsystems clearly by register range. For future reading, the RXXG/TXXG, MSTAT, and MDIO sections are likely the highest-value regions.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/tp.c`
- Purpose: minimal T1 Transport Processor control layer covering initialization, reset, interrupt masking/acknowledgment, and checksum offload toggles.
- Important symbols/configuration: `tp_init()` programs `A_TP_IN_CONFIG`, `A_TP_OUT_CONFIG`, `A_TP_GLOBAL_CONFIG`, and T2-only pause deadlock avoidance via `A_TP_TX_DROP_CONFIG` with `DROP_MSEC`/`DROP_PKTS_CNT`. `struct petp` just wraps the adapter pointer.
- Dependencies: `common.h`, `regs.h`, `tp.h`, optional FPGA register definitions. Relies on MMIO register constants/macros like `F_TP_*`, `V_*`, and `t1_is_asic()/is_T2()`.
- Integration role: adapter-wide TP submodule used by `subr.c` during module init/reset and interrupt enable/disable. API is intentionally narrow.
- Risks: `t1_tp_intr_handler()` only acks and returns, with no substantive decoding for ASIC TP interrupts; `t1_tp_create()` ignores `tp_params *p`; FPGA support explicitly treats TP interrupts as unsupported, so behavior is split and easy to overlook.
- Study notes: this file is more control-plane than protocol implementation. Real TP behavior likely lives elsewhere; here the key value is register programming order and feature toggles.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/tp.h`
- Purpose: T1 TP public declarations plus a transport MIB snapshot layout.
- Important symbols: `TP_MAX_RX_COALESCING_SIZE`, `struct tp_mib_statistics` with IP/TCP counters mirrored as hi/lo words, opaque `struct petp`, and the TP control API (`create/destroy`, interrupt ops, checksum offload setters, reset).
- Dependencies: `common.h` for `adapter_t` and `tp_params`.
- Integration role: exposes TP control functionality to the rest of the cxgb driver without leaking the implementation struct.
- Risks/study notes: this header duplicates a MIB layout conceptually similar to `cxgb3/common.h`’s `tp_mib_stats`; keep T1 vs T3 generations separate when comparing structures.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/vsc7326.c`
- Purpose: T1 driver for the Vitesse VSC7326 MAC used on 1G boards, including raw register I/O over TPI, reset/BIST/init sequences, MAC ops, and stats accumulation.
- Important symbols/configuration: `vsc_read/vsc_write()` implement serialized indirect register access via `adapter->mac_lock`; `vsc7326_reset` and `vsc7326_portinit` are hardcoded initialization tables; `WM_DISABLE/WM_ENABLE` are flow-control workaround watermarks; `vsc7326_ops` provides the `cmac_ops` implementation.
- Dependencies: `gmac.h`, `elmer0.h`, `vsc7326_reg.h`, plus TPI helpers from elsewhere. Uses Chelsio `cmac`, `t1_rx_mode`, and stats structures.
- Integration role: board-specific MAC backend selected from `t1_board[]`; `t1_vsc7326_ops` exposes create/reset entry points consumed by generic board initialization in `subr.c`.
- Risks: initialization is table-driven magic-number heavy; several interrupt callbacks are stubs returning `0`, so interrupt responsibility may be elsewhere or missing; `run_table()` logs `INITBLOCK_SLEEP` with `pr_err`, which is noisy and suggests debug-era residue.
- Study notes: `mac_set_speed_duplex_fc()` is the main operational logic, including speed-specific `REG_DEV_SETUP`, `REG_DBG`, `REG_TX_IFG`, and pause settings. `rmon_update()` shows how 32-bit hardware counters are accumulated into 64-bit software stats with rollover handling.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/vsc7326_reg.h`
- Purpose: register map and statistic IDs for the VSC7321/VSC7326 MAC family.
- Important symbols/configuration: `CRA(blk, sub, adr)` encodes the device’s composite register addressing scheme; the file defines system, BIST, FIFO, SPI4, 10GbE/tri-speed MAC, MII management, ingress filtering, and RMON statistic register IDs.
- Dependencies: none beyond consumers using these macros.
- Integration role: ABI header backing `vsc7326.c`; especially important for table-driven initialization and indirect register access.
- Risks: comments mention VSC7321 while the driver file targets VSC7326; the file explicitly says not all registers are used, so consumers must separate authoritative hardware layout from actual driver support.
- Study notes: the statistics enum values map directly into `CRA(0x4, pn, reg)` addressing, which explains the compact `port_stats_update()` implementation.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/Makefile`
- Purpose: Kbuild entry for the Chelsio T3 (`cxgb3`) driver.
- Important symbols/configuration: `obj-$(CONFIG_CHELSIO_T3) += cxgb3.o`; `cxgb3-objs` aggregates main driver, PHY backends (`ael1002.o`, `vsc8211.o`, `aq100x.o`), hardware blocks (`t3_hw.o`, `mc5.o`, `xgmac.o`, `sge.o`, `l2t.o`), and offload support (`cxgb3_offload.o`).
- Dependencies: Kconfig symbol `CONFIG_CHELSIO_T3`; object list defines the build composition boundary for this subset.
- Integration role: useful roadmap of which source files form the core module and which PHY/MAC helpers are linked in.
- Risks/study notes: no conditional per-PHY objects here, so support selection is likely runtime/board-table based rather than build-time modular within `cxgb3`.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/adapter.h`
- Purpose: central private data structures for the T3 driver, especially adapter, per-port state, SGE queueing, and helper accessors.
- Important symbols/configuration: `struct adapter` aggregates MMIO base, PCI device, params, interrupt stats, T3 modules (`sge`, `mc7`, `mc5`), port netdevs, work items, locks, and debugfs root. `struct port_info` embeds `cphy`, `cmac`, `link_config`, iSCSI config, and qset assignment. `struct sge_fl/rspq/txq/qset/sge` define the driver’s queueing model.
- Dependencies: Linux PCI/net/IRQ/work/timer primitives, `t3cdev.h`, `asm/io.h`, and common Chelsio types.
- Integration role: this is the private state contract used across almost every T3 source file. Inline helpers like `t3_read_reg`, `t3_write_reg`, `adap2pinfo`, `phy2portid`, and `offload_running` are convenience entry points into that state.
- Risks: many counters and queue fields are mutable from IRQ/NAPI/workqueue contexts, so correct lock ownership matters; `phy2portid()` only distinguishes between port 0 and “not port 0”, which assumes `MAX_NPORTS == 2`.
- Study notes: queue structs cleanly separate hardware ring bookkeeping, software descriptors, and telemetry; this is the file to anchor any future SGE or interrupt-flow reading.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/ael1002.c`
- Purpose: T3 PHY support for multiple 10G PHY families/modules: AEL1002, AEL1006, AEL2005, AEL2020, QT2045, and direct XAUI.
- Important symbols/configuration: `struct reg_val` plus `set_phy_regs()` provides table-driven MDIO programming; `ael_i2c_rd()` reads module EEPROM through PHY-side I2C bridge; `ael2xxx_get_module_type()` classifies optical/twinax modules; each PHY family has its own `cphy_ops` and `*_phy_prep()` initializer.
- Dependencies: `common.h`, `regs.h`, T3 MDIO helpers, GPIO register access, LASI helpers, EDC firmware loading via `t3_get_edc_fw()`, and XGMAC register access for direct XAUI.
- Integration role: runtime-selected PHY backend layer beneath T3 link management. Handles reset, interrupt enable/clear/dispatch, link status reporting, module hotplug, and EDC firmware staging.
- Risks: many reset/setup flows depend on long sleeps and undocumented magic-register sequences; module detection and EDC reload paths are stateful through `phy->priv` and `phy->modtype`, so partial reset failures could leave stale mode assumptions; some reset paths re-enable interrupts by calling another PHY family’s helper (`ael2020_reset()` ends with `ael2005_intr_enable()`), which is intentional but easy to misread.
- Study notes: the file is organized by PHY family, and the recurring pattern is `*_reset`, `*_intr_*`, `*_get_link_status`, then `*_phy_prep`. The twinax/SR EDC branching is the main behavior to track.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/aq100x.c`
- Purpose: T3 PHY driver for Aquantia AQ100x 1000/10GBASE-T hardware.
- Important symbols/configuration: register enums partition PMA/PMD, XGXS, ANEG, and vendor spaces; `aq100x_ops` supports reset, interrupt handling, autoneg enable/restart, advertisement programming, loopback, power-down, and link-status decode.
- Dependencies: `common.h`, `regs.h`, MDIO helpers, GPIO bit definitions used for hard reset, and generic `cphy_init`.
- Integration role: copper PHY backend for boards using AQ100x. `t3_aq100x_phy_prep()` performs a hard GPIO reset, waits for firmware/MDIO readiness, validates firmware version and XAUI settings, and exits permissively even on some failures to avoid aborting adapter prep.
- Risks: prep path intentionally tolerates some failed/`0xffff` reads and XAUI mismatches, which is pragmatic for bring-up but weakens strict fault detection; `aq100x_set_speed_duplex()` is unsupported, so callers must rely on autonegotiation policy.
- Study notes: `aq100x_get_link_status()` decodes speed from `AQ_ANEG_STAT` bitfields instead of standard link partner resolution helpers; the device’s firmware state materially affects initialization, unlike simpler PHYs.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/common.h`
- Purpose: T3 cross-driver core header defining capabilities, shared structs, helper macros, module interfaces, and major function prototypes.
- Important symbols/configuration: logging macros `CH_ERR/WARN/ALERT/MSG/DBG`; capability and size constants (`MAX_NPORTS`, `RSS_TABLE_SIZE`, `SGE_QSETS`, `SGE_*_PER_SET`); core state structs (`adapter_info`, `mac_stats`, `tp_params`, `sge_params`, `adapter_params`, `link_config`, `mc5`, `mc7`, `cmac`, `cphy`); `struct cphy_ops` contract; MDIO wrappers and `cphy_init()`.
- Dependencies: Linux kernel/net/ethtool/mdio headers, `version.h`, and later `adapter.h`.
- Integration role: the main internal API surface for `cxgb3`. It bridges hardware blocks, PHY/MAC backends, SGE, TP, firmware loading, interrupts, and link control.
- Risks: very broad header with deep coupling; ordering matters because it includes `adapter.h` near the end after defining shared types used there. Any change to common enums/structs is high blast radius.
- Study notes: separate T3 concepts from T1 names carefully. This file is the best map for subsystem boundaries and exported helper routines.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/cxgb3_ctl_defs.h`
- Purpose: shared control-plane definitions for querying adapter/offload capabilities and setting up RDMA/iSCSI related resources.
- Important symbols/configuration: control opcode enum (`GET_*`, `ULP_ISCSI_*`, `RDMA_*`), and payload structs like `tid_range`, `mtutab`, `iff_mac`, `iscsi_ipv4addr`, `ddp_params`, `adap_ports`, `ulp_iscsi_info`, `rdma_info`, `rdma_cq_op`, `rdma_cq_setup`, `rdma_ctrlqp_setup`, `ofld_page_info`, `ch_embedded_info`.
- Dependencies: `net_device`, `pci_dev`, and whatever control path dispatches these opcodes.
- Integration role: protocol between core driver/offload users and management clients inside the kernel stack, not a userspace ioctl ABI.
- Risks/study notes: opcode numbers are fixed ABI-like values for internal control dispatch, so renumbering is dangerous; several structs contain raw pointers, confirming this interface is kernel-internal rather than userspace-safe.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/cxgb3_defs.h`
- Purpose: small helper header for TID table lookups in the cxgb3 offload path.
- Important symbols/configuration: `atid2entry()`, `stid2entry()`, `lookup_tid()`, `lookup_stid()`, `lookup_atid()`, plus `VALIDATE_TID`.
- Dependencies: `linux/skbuff.h`, `net/tcp.h`, `t3cdev.h`, and `cxgb3_offload.h` for `tid_info` and TID-table entry types.
- Integration role: centralizes translation from hardware TID/ATID/STID numbers into software connection/listener structures.
- Risks: pointer-range checks in `lookup_stid()`/`lookup_atid()` assume table layout and freelist encoding conventions; misuse with corrupted tables could produce subtle false negatives rather than hard failures.
- Study notes: `lookup_tid()` additionally requires a non-NULL `client`, so “present in range” and “active/owned” are intentionally distinct.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/cxgb3_ioctl.h`
- Purpose: legacy driver-specific ioctl ABI definitions for cxgb3 management and diagnostics.
- Important symbols/configuration: ioctl command enum (`CHELSIO_GETMTUTAB`, `CHELSIO_LOAD_FW`, `CHELSIO_SET_TRACE_FILTER`, `CHELSIO_*QSET*`, etc.), context type enum, and payload structs (`ch_reg`, `ch_cntxt`, `ch_desc`, `ch_mem_range`, `ch_qset_params`, `ch_pktsched_params`, `ch_mtus`, `ch_pm`, `ch_tcam`, `ch_tcb`, `ch_tcam_word`, `ch_trace`); `SIOCCHIOCTL` is based on `SIOCDEVPRIVATE`.
- Dependencies: constants like `NMTUS`, `TCB_SIZE`; Linux net ioctl namespace via `SIOCDEVPRIVATE`.
- Integration role: user-visible control/inspection ABI for privileged tooling talking to the driver through netdevice ioctls.
- Risks: this is a stable ABI surface in practice; many structs have fixed-width fields and packed semantic expectations, so layout changes are compatibility breaks. `struct ch_mem_range` uses a trailing flexible buffer and version field, so callers must size allocations correctly.
- Study notes: compare with `cxgb3_ctl_defs.h`: that file is kernel-internal control dispatch, this file is explicit userspace ioctl framing.
