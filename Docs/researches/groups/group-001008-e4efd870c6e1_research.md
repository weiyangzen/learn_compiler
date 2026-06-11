## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_3_regs.h`
Auto-generated register map for Goya DMA channel 3 (`DMA_CH` prototype). It defines MMIO offsets for basic LDMA transfers (`LDMA_SRC/DST_ADDR_*`, `LDMA_TSIZE`, `COMIT_TRANSFER`), completion/error reporting (`ERRMSG_*`, `RD_COMP_*`, `WR_COMP_*`), status snapshots (`STS0..4`, `*_STS`), rate limiting, and a larger TDMA programming window with per-dimension ROI/stride/start-offset registers for source and destination.

Important symbols are the channel-specific offsets rooted at the `0x419000` range; the TDMA block starts at `mmDMA_CH_3_TDMA_CTL` and spans multiple ROI slots `0..4`. Integration is through inclusion by [goya_regs.h], and the absolute base relationship is visible in `goya_blocks.h` (`mmDMA_CH_3_BASE = 0x7FFC419000ull`). Risks: this file is pure ABI surface, so renaming or “fixing” typos like `COMIT_TRANSFER` would break consumers; 64-bit addresses are split across `_LO/_HI`, so caller code must assemble/program them correctly; all semantics beyond names must come from hardware docs or driver code not shown here. Study note: compare this against channel 4 and note it is structurally identical except for base offsets.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_4_regs.h`
Auto-generated register map for DMA channel 4, same `DMA_CH` prototype as channel 3. It exposes the same functional groups: configuration, error/completion writeback, LDMA source/destination/size/commit, status capture, read/write rate limiting, and a multi-axis TDMA configuration area.

The address block is shifted to `0x421000`, matching `mmDMA_CH_4_BASE` in `goya_blocks.h`. Integration role is the same as channel 3: a per-engine MMIO definition aggregated by `goya_regs.h`. Risks are identical: hardware-facing macro names are fixed ABI, split high/low address programming is error-prone, and the large repeated TDMA register set invites off-by-one mistakes in dimension indexing. Study note: the identical layout across channels implies software can often parameterize by base address rather than special-case channel number.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_macro_masks.h`
Bitfield definitions for the `DMA_MACRO` block. Purpose is to describe how to pack/unpack individual control/status registers declared in `dma_macro_regs.h`: LBW/HBW range hit bits, range masks/base fields, read/write enable and credit values, and RAZWI-related valid/ID fields.

Important symbols are the paired `_SHIFT`/`_MASK` macros, especially the 26-bit LBW range fields, 50-bit HBW ranges split into `49_32` and `31_0`, and the credit widths (`0x3FF`). Dependencies are naming-coupled to `dma_macro_regs.h`; integration occurs through `goya_regs.h`, which includes both regs and masks. Risks: this header encodes field widths only, not valid programming sequences; some registers such as `DMA_MACRO_SRAM_BUSY` have no explicit field macros, so consumers must treat them carefully; HBW address ranges require multi-register assembly. Study note: this file is useful when reverse-mapping raw register dumps into meaningful fields.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_macro_regs.h`
Register offsets for the `DMA_MACRO` block, which appears to centralize DMA address-range filtering/routing and access regulation. It exposes 16 LBW range mask/base slots, 8 HBW range slots with split high/low words, global read/write enable and credit registers, SRAM busy, and RAZWI-related observability/status registers.

The key symbols are the dense window from `mmDMA_MACRO_LBW_RANGE_HIT_BLOCK` through `mmDMA_MACRO_RAZWI_HBW_RD_ID`, rooted at `0x4B0000`. Integration is explicit in `goya_blocks.h` via `mmDMA_MACRO_BASE` and in `goya_regs.h` via direct inclusion. Risks: the block mixes narrow LBW and split HBW addressing models, so software must not assume homogeneous field widths; range slot numbering matters and is not self-describing here. Study note: read together with `dma_macro_masks.h`; the regs file gives placement, the masks file gives field interpretation.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_nrtr_masks.h`
Bitfield definitions for the DMA network/router (`DMA_NRTR`, prototype `IF_NRTR`). It covers credit configuration, arbitration debug state, split-transaction tuning, range-hit/range-base/range-mask programming for HBW/LBW, regulator enable/result fields, and scramble toggles.

Important configuration points are `DMA_NRTR_HBW_MAX_CRED_*` / `LBW_MAX_CRED_*`, `DMA_NRTR_SPLIT_CFG_*` flags, per-direction saturation/reset-timeout fields, and the range-hit/mask/base encodings. Dependencies are the corresponding registers in `dma_nrtr_regs.h`; `goya_regs.h` pulls this mask header into the common aggregate include set. Risks: multiple fields are semantically similar but not identical across HBW/LBW and read/write paths; the visible typo `WPLIT_WR_TST_TOLEN` is part of the generated ABI and should not be “corrected.” Study note: this is the main field reference for interpreting DMA fabric tuning registers.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_nrtr_regs.h`
MMIO offsets for the DMA interconnect/router block. It defines groups for max-credit registers, arbitration/debug views, split coefficient tables `0..9`, split read/write limit controls, HBW/LBW address-range tables, regulator controls/results, and scrambling controls.

The base window starts at `0x1C0100`; notable multi-entry tables are `SPLIT_COEF_*`, HBW range arrays `0..7`, and LBW range arrays `0..15`. Integration role is clear from `goya_blocks.h` (`mmDMA_NRTR_BASE`) and `goya_regs.h`. Risks: the router exposes many repeated tables with distinct cardinalities (8 HBW vs 16 LBW), so array bounds matter; some timeouts are split into `_0/_1` registers without explanation in this subset. Study note: pair with `dma_nrtr_masks.h` and compare naming with `mme1_rtr_*` to spot shared router design patterns.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_0_masks.h`
Bitfield layout for DMA queue manager 0 (`QMAN` prototype). It covers global enable/stop/protection/error bits, secure/non-secure properties, queue state, producer queue (PQ) setup/push/status/rate limiting, completion queue (CQ) setup/status/rate limiting, and command-processor (CP) message/fence/debug fields.

Important symbols include global control fields (`GLBL_CFG0/1`, `GLBL_PROT`, `GLBL_ERR_CFG`), queue capacity/inflight controls (`PQ_CFG1`, `CQ_CFG1`), direct push descriptors (`PQ_PUSH0..3`), and CP fence/status fields. Dependencies are structural: these masks interpret `dma_qm_0_regs.h` and are later composed into higher-level convenience macros in `goya_masks.h`. Risks: this header mixes multiple sub-engines inside one QMAN block, so consumers must not treat all fields as DMA datapath controls; queue pointers, sizes, and inflight limits are raw numeric fields with no validation here. Study note: this is the most semantically rich mask file in the subset because `goya_masks.h` builds many convenience masks from it.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_0_regs.h`
Register offsets for DMA queue manager 0. It maps the global QMAN controls, producer/completion queues, CP message bases, LDMA offset programming for the CP, fence tracking, and buffer inspection registers.

The block is rooted at `0x400000`, matching `mmDMA_QM_0_BASE` in `goya_blocks.h`. Important groups are `GLBL_*`, `PQ_*`, `CQ_*`, `CP_*`, and debug buffer windows `PQ_BUF_*` / `CQ_BUF_*`. Integration is direct: `goya_regs.h` includes it, and `goya_masks.h` defines several high-level enable/stop/error masks specifically using QM0 bit positions. Risks: because higher-level macros key off QM0 field names, it implicitly serves as the canonical layout for other DMA QMs; any divergence across engines would be hazardous, though not shown here. Study note: use this as the reference layout when reading QM1-4, which appear as rebased clones.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_1_regs.h`
Register offsets for DMA queue manager 1. It matches the same `QMAN` layout as QM0, rebased to the `0x408000` region.

Important symbols mirror QM0 exactly: `GLBL_*`, `PQ_*`, `CQ_*`, `CP_*`, and queue buffer debug registers. Dependencies are on shared naming conventions rather than includes; this file is aggregated by `goya_regs.h`, and the absolute block base is also listed in `goya_blocks.h`. Risks: there is no dedicated mask header shown for QM1, so software likely reuses QM0 field definitions where layouts match; that is efficient but creates silent breakage risk if hardware revisions ever diverge. Study note: treat this as a pure address rebasing of QM0 unless other source proves otherwise.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_2_regs.h`
Register offsets for DMA queue manager 2, again the same `QMAN` register layout translated to base `0x410000`. It exposes the same global, PQ, CQ, CP, fence, and debug-buffer register families.

Its integration role is straightforward: one per-DMA-engine QMAN definition aggregated through `goya_regs.h` and anchored by `goya_blocks.h`. Risks are the same as QM1: software likely assumes field compatibility with QM0 because only QM0 masks are visible here. Study note: the regular `0x8000` spacing between DMA QM blocks in `goya_blocks.h` helps confirm the hardware tiling pattern.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_3_regs.h`
Register map for DMA queue manager 3 at base `0x418000`. Structure is unchanged from earlier QMAN instances: global control/status, producer queue, completion queue, CP programming, fences, and buffer inspection.

The file’s purpose is purely ABI definition for the fourth DMA QMAN instance. Dependencies and integration are the same as other QM reg headers, via `goya_regs.h` and `goya_blocks.h`. Risks: repeated large macro sets make copy/paste or lookup mistakes easy when correlating engine number to MMIO address; visible aliasing in `goya_masks.h` only covers some QM1-4 fields, not the whole block. Study note: compare the base with `dma_ch_3_regs.h`; QM and DMA channel for the same engine are adjacent but separate blocks.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_4_regs.h`
Register map for DMA queue manager 4 at base `0x420000`, structurally identical to QM0-3. It provides the final DMA QMAN instance in this subset.

Important groups remain `GLBL_*`, `PQ_*`, `CQ_*`, and `CP_*`; the address range ends with queue buffer inspection registers at `0x42030C`. Integration role is as the companion QMAN for DMA channel 4, reflected in `goya_blocks.h`. Risks: as with the other cloned QMAN headers, the absence of per-instance mask files in this subset implies field reuse assumptions elsewhere. Study note: channels/QMs 0-4 form a consistent replicated hardware cluster in the memory map.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/goya_blocks.h`
Top-level block memory map for the Goya ASIC. It defines absolute base addresses, max offsets, and section sizes for a very large set of hardware units: DMA, MME, TPC, SRAM router tiles, PCIe, CPU, PSOC, PLLs, monitoring/debug blocks, and trace infrastructure.

Important symbols here are the `mm<block>_BASE`, `<BLOCK>_MAX_OFFSET`, and `<BLOCK>_SECTION` triplets. For this subset, the most relevant entries are `mmDMA_QM_[0-4]_BASE`, `mmDMA_CH_[0-4]_BASE`, `mmDMA_NRTR_BASE`, `mmDMA_MACRO_BASE`, `mmIC_PLL_BASE`, `mmMC_PLL_BASE`, and `mmMME1_RTR_BASE`. Dependencies are none beyond consumers including it; `goya_regs.h` includes this file first to ground all relative register offsets. Risks: this is hardware ABI and address-space contract, so even formatting-only edits can be dangerous if tooling parses it; `MAX_OFFSET` and `SECTION` are distinct and must not be conflated. Study note: this file is the quickest way to understand Goya’s physical MMIO topology and replicated engine tiling.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/goya_masks.h`
Handwritten convenience mask header layered on top of the generated register/mask headers. It collects frequently used multi-bit control masks for DMA/MME/TPC queue managers and reset flows, plus interrupt-field extraction masks and a few cross-instance aliases.

Important symbols include `QMAN_DMA_ENABLE`, `QMAN_DMA_FULLY_TRUSTED`, `QMAN_DMA_STOP`, `QMAN_DMA_ERR_MSG_EN`, the analogous MME/TPC macros, reset macros like `DMA_MME_TPC_RESET` and `RESET_ALL`, idle masks, and explicit aliases such as `DMA_QM_1_GLBL_CFG1_DMA_STOP_SHIFT`. Dependency is explicit: it includes `goya_regs.h`, then references many shift/mask macros from generated headers. Integration role is high-value: this is the bridge from raw field definitions to reusable driver policy constants. Risks: many macros hardcode QM0/TPC0/MME canonical field names, so they assume register-layout uniformity across replicated blocks; operator precedence in reset macros relies on C macro expansion and should be reviewed carefully before reuse in more complex expressions. Study note: this is the best file in the subset for understanding what the driver authors considered common control sequences.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/goya_regs.h`
Aggregate include header for Goya register and mask definitions. It pulls in the block map, many generated per-unit reg headers, selected mask headers, and defines a handful of extra absolute register aliases and convenience addresses.

Important symbols are mostly imported, but the locally defined constants matter: `mmPCIE_DBI_DEVICE_ID_VENDOR_ID_REG`, `mmPCIE_DBI_MSIX_DOORBELL_OFF`, several `SYNC_MNGR_*` offsets, and `mmGIC_DISTRIBUTOR__5_GICD_SETSPI_NSR`. Dependencies are broad and visible through the large include list; this header is the integration nexus for the ASIC register namespace. Risks: include-order matters because downstream headers may rely on prior definitions; the file mixes generated includes with handwritten aliases, so regeneration tooling may not manage the whole surface. Study note: if code includes only one Goya register header, this is likely it.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/ic_pll_regs.h`
Generated register offsets for the IC PLL block (`PLL` prototype). It exposes core divider/configuration registers (`NR`, `NF`, `OD`, `NB`, `CFG`), lock/loss/reset controls, per-output divider factor/command/select/enable/busy registers, clock gating/relaxation, and reference/frequency-monitoring registers.

The block lives in the `0x4A3100` region, which aligns with the IC PLL base information in `goya_blocks.h`. Dependencies are minimal: this is a standalone reg definition later aggregated by `goya_regs.h`. Risks: PLL programming is sequencing-sensitive, but this file provides only offsets, not safe orderings; the repeated `_0..3` divider subregisters are easy to mismatch. Study note: compare with `mc_pll_regs.h`; they appear to share the same template with only the base address changed.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mc_pll_regs.h`
Generated register offsets for the MC PLL block, same `PLL` prototype as the IC PLL. It contains the same register families: feedback/reference/output divider controls, lock/loss/reset, divider programming lanes `0..3`, clock gating, and reference threshold/frequency-calculation registers.

The base is `0x4A1100`, matching the MC PLL location from `goya_blocks.h`. Integration is through `goya_regs.h`. Risks mirror the IC PLL header: no semantic guardrails, many repeated indexed registers, and sequencing must come from driver logic or hardware docs outside this prompt. Study note: the structural identity with `ic_pll_regs.h` is a strong hint that PLL handling code can be shared per-instance.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme1_rtr_masks.h`
Extensive bitfield definitions for the `MME1_RTR` router block (`MME_RTR` prototype). It covers separate HBW and LBW arbitration for read/write request/response paths, max-credit controls, debug arbitration views, split-transaction tuning, address-range filters, regulator control/results, and scrambling enable.

Important symbols are the large families of `_ARB_*`, `_MAX_CREDIT_*`, `SPLIT_*`, `HBW_RANGE_*`, `LBW_RANGE_*`, and regulator/scrambler fields. Dependencies are paired with `mme1_rtr_regs.h`; `goya_regs.h` explicitly includes this mask header. Risks: this header is very dense and heavily repetitive, so confusing request vs response or HBW vs LBW fields is easy; the generated typo `WPLIT_WR_TST_TOLEN` must be treated as stable ABI. Study note: it is useful to compare this with `dma_nrtr_masks.h` because both represent router-style fabrics with similar split/range/regulator concepts.

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme1_rtr_regs.h`
Register offsets for the `MME1_RTR` block. It defines MMIO locations for HBW/LBW arbitration registers across read/write request/response paths, per-direction max credits, debug arbitration state, split coefficient tables, range hit/mask/base tables, regulator controls/results, and scrambling.

The address space starts at `0x40100` relative to the MME1 router block, and the repeated table structure closely mirrors the DMA router layout. Integration is visible via `goya_blocks.h` (`mmMME1_RTR_BASE`) and `goya_regs.h`. Risks: the block has many similarly named arrays with different semantic roles; software must preserve the distinction between absolute block base from `goya_blocks.h` and these relative register offsets. Study note: this file plus `mme1_rtr_masks.h` provide a full low-level map of one MME router instance and are a good template for understanding other router blocks not shown here.
