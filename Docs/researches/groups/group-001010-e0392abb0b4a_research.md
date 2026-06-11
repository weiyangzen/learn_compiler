## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/pci_nrtr_masks.h`
- Auto-generated bitfield map for the Goya `PCI_NRTR` block. It defines shifts/masks for PCI router credit control, arbitration debug state, split/ordering policy, address-range filters, regulator results, and scrambling enable bits.
- Important groups: `PCI_NRTR_HBW_MAX_CRED_*` and `PCI_NRTR_LBW_MAX_CRED_*` size request/response credits; `PCI_NRTR_DBG_*_ARB*` expose per-direction arbitration state and max credit; `PCI_NRTR_SPLIT_*` configures read/write throttling, timeout, ordering, and mesh selection; `*_RANGE_*` encode HBW/LBW hit, mask, and base fields; `PCI_NRTR_RGLTR_*` and `*_SCRAMB_*` control ancillary features.
- Dependency/integration: meant to pair with `pci_nrtr_regs.h`, where code writes the register offsets and uses these masks to pack/unpack fields. Risk is high because several fields are repeated with similar names and widths, and one symbol family is spelled `WPLIT` rather than `SPLIT`, so consumers must match names exactly. Study by mapping each mask group to its register name and noting the common 6-bit credit / 16-bit saturation / 32-bit timeout patterns.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/pci_nrtr_regs.h`
- Auto-generated MMIO register offsets for the `PCI_NRTR` hardware router attached to PCI.
- Important layout: low offsets cover credit and debug arbitration (`0x100`-`0x330`); `SPLIT_COEF_0..9`, `SPLIT_CFG`, saturation, reset-token, and timeout registers occupy `0x400`-`0x460`; HBW and LBW range programming spans `0x470`-`0x58C`; regulator and scrambling controls end the block at `0x590`-`0x604`.
- Dependency/integration: this file provides addresses only and relies on `pci_nrtr_masks.h` for field decoding. Risks are off-by-one errors in the indexed range tables and the atypical `mmPCI_NRTR_WPLIT_WR_TST_TOLEN` name. Study notes: the repeated `_0.._7` and `_0.._15` sequences imply firmware/driver loops rather than one-off accesses.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/pcie_aux_regs.h`
- Auto-generated register address map for `PCIE_AUX`, a PCIe sideband/control block rather than the main transaction wrapper.
- Important clusters: BAR start/limit programming (`BAR0`-`BAR5`), PCIe capability knobs (`MAX_RD_REQ_SIZE`, `MAX_PAYLOAD_SIZE`, `EXT_TAG_EN`, `RCB`, ordering/snoop bits), hotplug/FLR/interrupt enable registers, LTSSM/link-state status, DBI access windows, wide diagnostic status buses (`BUS_0..28`), RAS descriptor info, and PM/L23 power-management controls.
- Integration role: likely used during PCIe bring-up, enumeration-facing configuration, and link/power diagnostics; unlike mask headers, this file exposes raw offsets only. Risk is semantic misuse of control versus status registers because names are close and no access qualifiers are given. Study notes: addresses are non-contiguous but clearly grouped by subsystem, so categorize by bring-up, hotplug/FLR, diagnostics, and PM when reading client code.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/pcie_wrap_regs.h`
- Auto-generated register offsets for `PCIE_WRAP`, the larger PCIe AXI/queue/doorbell wrapper around the endpoint.
- Important groups: PHY reset and outstanding-request controls; a large indirect AXI transaction interface (`IND_AW*`, `IND_W*`, `IND_AR*`, `IND_R*`, `BRESP`); miscellaneous TLP metadata for master/slave paths (`*_MISC_INFO*`); queue and doorbell programming (`MAX_QID`, DB base/mask, SQ pop/data, DB interrupts); MMU bypass and ASID settings for DMA and non-DMA traffic; protocol override registers (`CACHE_OVR`, `PROT_OVR`, `ARUSER/AWUSER`); drain/error/E2E control.
- Integration role: this looks like the central software-visible bridge between PCIe traffic and internal AXI fabrics. Risks are substantial because many override knobs can weaken normal translation/protection behavior, and the indirect AXI interface exposes many handshake-level details. Study notes: treat the file as several sub-blocks, especially indirect-access engine, queue/doorbell machinery, translation identity, and debug/error paths.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_emmc_pll_regs.h`
- Auto-generated register offsets for the `PSOC_EMMC_PLL` instance, one of several PLL blocks with the same template.
- Important symbols: base PLL parameters (`NR`, `NF`, `OD`, `NB`, `CFG`), lock/loss handling (`LOSE_MASK`, `LOCK_INTR`, `LOCK_BYPASS`, `RST`, `DATA_CHNG`), divider programming (`DIV_FACTOR_*`, `DIV_FACTOR_CMD_*`, `DIV_SEL_*`, `DIV_EN_*`, `DIV_FACTOR_BUSY_*`), clock gating/relaxation, and reference/frequency monitor registers.
- Integration role: provides the address map needed to program or monitor the eMMC-domain clock tree. Risk is mostly operational: these are low-level clock-control registers with no field masks here, so any caller needs an external spec or sibling mask header elsewhere. Study notes: compare this file with the MME and PCI PLL headers; they are structurally identical except for base address.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_etr_regs.h`
- Auto-generated register offsets for `PSOC_ETR`, which matches an embedded trace router/trace sink style block.
- Important groups: ring/buffer pointers and sizing (`RSZ`, `RRD`, `RRP`, `RWP`, `RWD`), trigger/control/mode/watermark registers, AXI/base-address controls, formatter/flush control (`FFSR`, `FFCR`, `PSCR`), integration test registers (`IT*`), claim/lock/authentication registers, and standard component/peripheral ID registers.
- Integration role: likely used for trace capture or debug data extraction in the PSOC domain. Risks are that this header gives only addresses, and many registers are diagnostic or security-sensitive (`LAR`, `AUTHSTATUS`). Study notes: the presence of CoreSight-style ID/auth registers is the strongest clue to treat this as debug infrastructure rather than normal runtime control.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_global_conf_masks.h`
- Auto-generated bitfield definitions for `PSOC_GLOBAL_CONF`, the broad PSOC-level configuration/reset/status block.
- Important areas: boot and firmware sequencing (`PCI_FW_FSM`, `BOOT_SEQ_*`, `SPI_IMG_STS`, `SPL_SOURCE`); scratch/semaphore/status registers; interrupt aggregation (`TIMEOUT_INTR`, `PERIPH_INTR`, combined interrupt bits); platform identity and strap sampling (`TARGETID`, `BOOT_STRAP_PINS`); reset topology (`PRSTN_RST_CFG`, `SW_ALL_RST_CFG`, `WD_RST_CFG`, `MNL_RST_CFG`, `UNIT_RST_N`); pad and bank configuration.
- Integration role: pairs with `psoc_global_conf_regs.h` and gives the field layout for system-level bring-up and reset orchestration. Risk is high because multiple reset config registers share the same bit layout but imply different reset sources, making accidental cross-use easy. Study notes: normalize the repeated reset-field groups first, then separately learn boot FSM bits and strap pins.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_global_conf_regs.h`
- Auto-generated MMIO offset table for the `PSOC_GLOBAL_CONF` block.
- Important layout: early registers cover boot/reset and firmware state; large indexed windows expose `SCRATCHPAD_0..31` and `SEMAPHORE_0..31`; midrange addresses hold app/bootloader/interrupt/strap/reset-source state; later ranges define extensive pad-control tables for 1.8V, 3.3V, default, and mux select entries.
- Dependency/integration: intended to be used with `psoc_global_conf_masks.h` for field packing and decoding. This is one of the highest-fanout integration headers in the set because it touches boot flow, interrupt routing, reset policy, and IO pad configuration. Study notes: the indexed register ranges strongly suggest helper macros or loops in client code; manual one-by-one handling would be error-prone.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_mme_pll_regs.h`
- Auto-generated register offsets for the `PSOC_MME_PLL` instance.
- Important symbols mirror the PLL template exactly: core multiply/divide controls, lock/loss/reset signaling, divider programming/command/busy status, clock gating/relaxation, and reference stability measurement.
- Integration role: clocks the MME-related domain using the same software model as the other PSOC PLLs. Risk/study note: because this file is structurally identical to `psoc_emmc_pll_regs.h` and `psoc_pci_pll_regs.h`, the main hazard is selecting the wrong base when abstracting common PLL code.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_pci_pll_regs.h`
- Auto-generated register offsets for the `PSOC_PCI_PLL` instance.
- Important groups are the same PLL template: `NR/NF/OD/NB/CFG`, lock/loss/reset, divider factors and commands, clock gating, and reference/frequency monitoring.
- Integration role: dedicated PLL programming surface for the PCI-related clock domain. Risk/study note: same layout as the other PLL headers, so reuse is easy but mix-ups are equally easy; any shared helper should parameterize the base cleanly.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_spi_regs.h`
- Auto-generated register offsets for the PSOC SPI controller, closely matching a Synopsys DesignWare SSI style register map.
- Important symbols: controller configuration (`CTRLR0/1`, `MWCR`, `SSIENR`, `SER`, `BAUDR`), FIFO thresholds and levels, status and interrupt registers, 36 data registers (`DR0..DR35`), receive sample delay, and ID/version registers.
- Integration role: provides the raw SPI MMIO surface for firmware-loading or peripheral access. Risks are standard controller-programming hazards: ordering around `SSIENR`, interrupt-clear side effects, and choosing the right data register count. Study notes: the presence of many `DRn` registers means accesses may be word-windowed rather than a single FIFO port abstraction.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_timestamp_regs.h`
- Auto-generated register offsets for `PSOC_TIMESTAMP`, a simple counter/timestamp block.
- Important symbols: control/status (`CNTCR`, `CNTSR`), current counter low/high (`CNTCVL/U`), base frequency ID (`CNTFID0`), and standard peripheral/component identification registers.
- Integration role: likely used as a free-running timebase for firmware or diagnostics. Risk is low in structure but callers must combine low/high counter halves correctly. Study notes: the sparse map and ARM-style PID/CID registers indicate a standard timer block with minimal device-specific embellishment.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x0_rtr_regs.h`
- Auto-generated register offsets for one internal SRAM router instance, `SRAM_Y0_X0_RTR`, based on prototype `IC_RTR`.
- Important groups: separate HBW and LBW arbitration registers for read requests, data, and write responses; per-direction max-credit registers; and debug arbitration/max registers.
- Integration role: exposes one tile-local router’s arbitration state/tuning points. Risk is mostly coordination: this file names only the X0 instance, so code that spans tiles must select the correct instance header or derive offsets elsewhere. Study notes: compare with the other `sram_y0_xN_rtr_regs.h` files; the layout is identical and only base offsets change.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x1_rtr_regs.h`
- Same auto-generated `IC_RTR` register layout as the X0 SRAM router, but for instance `SRAM_Y0_X1_RTR`.
- Important symbols repeat the HBW/LBW arbitration, credit-max, and debug registers with base addresses in the `0x205xxx` range.
- Integration role: second router instance in the same row. Risk/study note: because names differ only by `X1`, bulk code should avoid hard-coded per-instance logic where a table-driven approach is possible.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x2_rtr_regs.h`
- Auto-generated register offsets for router instance `SRAM_Y0_X2_RTR`.
- Important layout is unchanged: HBW/LBW request/data/response arbiters, max-credit controls, and debug views.
- Integration role: another identical fabric-node definition, useful for per-router tuning or diagnostics. Risk/study note: identical structure means abstraction is straightforward, but human review can miss instance mismatches because only the address block changes.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x3_rtr_regs.h`
- Auto-generated register offsets for `SRAM_Y0_X3_RTR`, following the same `IC_RTR` template.
- Important symbols again cover HBW/LBW arbiter state and limit registers plus debug arbitration state.
- Integration role: tile-local router definition for the X3 position. Study note: cluster these router headers together when building mental models; they encode topology repetition more than new semantics.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/sram_y0_x4_rtr_regs.h`
- Auto-generated register offsets for `SRAM_Y0_X4_RTR`, another repeated `IC_RTR` instance.
- Important symbols are the same arbitration and max-credit registers seen in X0-X3, with base addresses now in the `0x211xxx` range.
- Integration role: fifth visible router instance in row `Y0`. Risk/study note: these headers are best treated as generated topology data; any manual edits or hand-maintained duplication in consuming code would be brittle.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/stlb_masks.h`
- Auto-generated bitfield definitions for the `STLB` block, which appears to be a shared TLB/cache invalidation unit.
- Important fields: cache invalidation producer/index/base address splits; feature enables for multi-page-size, lookup, bypass, tracing, follower, and caching; AXI cache attributes; hop configuration; link-list lookup mask and enable/clear bits; invalidate-all sequencing; invalidate status counters; SRAM init busy indicators.
- Integration role: pairs with `stlb_regs.h` and provides all field-level decoding needed for TLB invalidation and feature setup. Risk is semantic: several enable bits interact (`LOOKUP_EN`, `BYPASS`, `CACHING_EN`) and bad combinations could disable translation behavior. Study notes: separate invalidation flow fields from persistent feature configuration before analyzing callers.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/stlb_regs.h`
- Auto-generated MMIO offsets for the `STLB` block.
- Important layout is compact: invalidation request/base registers at `0x490010`-`0x490018`, feature and AXI cache config through `0x49002C`, link-list control and invalidate-all/state registers through `0x490048`, and `SRAM_INIT` at `0x49004C`.
- Dependency/integration: meant to be consumed with `stlb_masks.h`. The small register count suggests this block is configured through a few high-leverage knobs rather than extensive tables. Study notes: the close one-to-one pairing with the mask header makes this an easy block to reverse-map.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_cfg_masks.h`
- Auto-generated bitfield definitions for the `TPC0_CFG` block, by far the richest control surface in this subset.
- Important content: tensor descriptor fields for kernel and QM paths (`BASE_ADDR`, `PADDING_VALUE`, `TENSOR_CONFIG`, per-dimension size/stride/base-offset for tensors 0-7); kernel launch metadata (`KERNEL_BASE_ADDRESS`, TID base/size dims, `SRF`, `KERNEL_CONFIG`, sync-object message); execution/runtime controls (`ROUND_CSR`, TBUF/SM/config-base addresses, flags, status, `TPC_CMD`, execute/stall, icache base, MSS config, interrupt cause/mask, TSB config); address-user fields (`ARUSER/AWUSER`) carrying ASID/MMBP metadata; MBIST control/pattern/memory status.
- Integration role: used with `tpc0_cfg_regs.h` to pack software command descriptors and runtime controls for one tensor processor core. Risks are very high because the header is enormous, highly repetitive, and mixes descriptor programming, execution control, MMU context, and self-test bits in one namespace. Study notes: break it into four mental models: kernel descriptors, QM descriptors, runtime/interrupt control, and MBIST/service fields.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_cfg_regs.h`
- Auto-generated register offset map for `TPC0_CFG`.
- Important layout: `KERNEL_TENSOR_0..7` register windows occupy the first large region; kernel launch metadata and `SRF_0..31` follow; runtime control/status registers sit around `0xE067FC`-`0xE06860`; a second near-identical `QM_TENSOR_0..7` and QM launch/SRF region starts at `0xE06A00`; MBIST registers end the block.
- Dependency/integration: address companion to `tpc0_cfg_masks.h`; consumers must combine these offsets with the corresponding field macros to program TPC descriptors and control execution. Risks are dominated by the duplicated kernel-vs-QM structure and long contiguous descriptor tables, where a single index or offset mistake will silently target the wrong tensor slot or path. Study notes: the register organization is regular enough to justify generated access helpers or table-driven metadata in higher-level code.
