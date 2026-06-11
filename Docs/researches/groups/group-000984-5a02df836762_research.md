## `sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2P.h`
- Purpose: private Gaudi2 driver header that defines ASIC-wide topology, queue counts, memory map constants, engine/interrupt enums, reserved synchronization objects, and the `gaudi2_device` per-ASIC state carried behind `hl_device->asic_specific`.
- Important symbols/config:
  - Firmware and timeout constants: `GAUDI2_LINUX_FW_FILE`, `GAUDI2_BOOT_FIT_FILE`, `GAUDI2_CPU_TIMEOUT_USEC`, preboot/boot-fit/CoreSight timeouts.
  - Queue/accounting layout: `NUMBER_OF_*_QUEUES`, `NUMBER_OF_HW_QUEUES`, `NUMBER_OF_QUEUES`, `GAUDI2_MAX_PENDING_CS`, `GAUDI2_NUM_TESTED_QS`.
  - Address-space layout: CPU FW/PMMU/HMMU/EDMA sizes, host VA windows (`VA_HOST_SPACE_*`), HBM virtual end, `DMA_MAX_TRANSFER_SIZE`.
  - Hardware capability bitfields: `HW_CAP_*`, grouped masks/shifts for DMMU/EDMA/MME/ROT/HBM scrambler/decoders/TPCs/NICs.
  - Core enums used across the driver: DMA/ROT/MME/TPC/DEC/HBM/EDMA IDs, MSI-X numbering in `enum gaudi2_irq_num`, block typing in `enum gaudi2_block_types`.
- Dependencies: pulls in user ABI (`habanalabs_accel.h`), common driver state (`../common/habanalabs.h`), boot interface, and Gaudi2-specific generated/public headers (`gaudi2.h`, packets, FW IF, async events). Many macros depend on generated register symbols like `mmDCORE0_*`.
- Integration role: this is the shared contract for other Gaudi2 C files. `gaudi2_coresight.c` relies on `CORESIGHT_TIMEOUT_USEC`, `HW_CAP_PMMU`, `HBM_ID_SIZE`, `DEC_ID_SIZE`, `TPC_ID_SIZE`, `EDMA_ID_SIZE`, and the `gaudi2_device` capability bitmap fields.
- Risks:
  - Many counts are manually mirrored against hardware topology; mismatches would corrupt array indexing or MSI-X assumptions.
  - Capability masks and shifts are hand-packed; errors here would silently misreport engine availability.
  - Some structures are intentionally partial in this subset: `gaudi2_device` comments mention fields like NIC/core-info/aux ops/hbm_cfg, but the visible struct only contains queue test and event-related fields, so other definitions must live elsewhere.
- Study notes: track how enum ordering is used as an ABI-internal index. Several later tables assume these enums are dense and stable.

## `sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2_coresight.c`
- Purpose: programs Gaudi2 CoreSight/debug infrastructure for user debug operations: STM, ETF, ETR, FUNNEL, BMON, and SPMU, and masks out debug blocks that correspond to fused-off/binned hardware units.
- Important symbols/config:
  - Static MMIO lookup tables `debug_stm_regs`, `debug_etf_regs`, `debug_funnel_regs`, `debug_bmon_regs`, `debug_spmu_regs` map CoreSight enum IDs to hardware base addresses. Entries set to `0` are treated as absent/stubbed.
  - `struct component_config_offsets` and the `*_binning_cfg_table` arrays define, per logical unit, which funnel/ETF/STM/SPMU/BMON entries belong to it so disabled units can be nulled out at init.
  - `gaudi2_coresight_timeout()` centralizes polling; PLDM mode stretches timeouts via `GAUDI2_PLDM_CORESIGHT_TIMEOUT_USEC`.
  - `gaudi2_config_*()` functions implement unit-specific sequencing, including unlock, stub detection, register programming, and optional output capture on disable for ETR/SPMU.
- Dependencies:
  - Uses offset macros from `gaudi2_coresight_regs.h`, topology/capability enums from `gaudi2P.h`, and generic Habanalabs helpers/macros such as `RREG32`, `WREG32`, `RMWREG32`, `hl_poll_timeout`, `hl_mem_area_inside_range`, `FIELD_PREP`.
  - Consumes UAPI debug payload types like `struct hl_debug_params_*` and opcodes like `HL_DEBUG_OP_STM`.
- Integration role:
  - `gaudi2_debug_coresight()` is the dispatcher called from the generic debug path.
  - `gaudi2_coresight_init()` consumes `hdev->asic_prop.*_enabled_mask` values to zero out debug register bases for disabled TPC/DEC/HBM/HMMU/XBAR/EDMA units, making later user requests harmless no-ops.
  - `gaudi2_halt_coresight()` is a reset/shutdown helper that disables ETFs and ETR.
- Risks:
  - The entire implementation depends on correct parallel ordering between enums and the large base-address arrays; a single enum drift breaks the wrong unit.
  - Zero-as-missing is overloaded for both real “not present” components and intentionally masked components; this avoids access but can hide misconfiguration.
  - Stub detection in PLDM mode relies on reads returning `0x0` from specific registers. If real hardware can legally return zero there, valid units would be skipped.
  - `gaudi2_etr_validate_address()` gates ETR buffers differently depending on `HW_CAP_PMMU`; mistakes in capability bring-up could wrongly reject or accept addresses.
  - `gaudi2_config_spmu()` interprets the caller’s output buffer layout as `[events..., overflow, cycle_count]`; callers must size it carefully.
- Study notes:
  - The repeated enable/disable patterns show the expected lifecycle for each CoreSight block.
  - `gaudi2_coresight_set_disabled_components()` is the key binning mechanism: it mutates global lookup tables once rather than branching on every later access.

## `sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2_coresight_regs.h`
- Purpose: defines normalized per-block register offsets for CoreSight components by subtracting each register symbol from a representative block base. This lets `gaudi2_coresight.c` add offsets to arbitrary per-instance base addresses.
- Important symbols/config:
  - Families of offset macros for FUNNEL (`mmFUNNEL_*_OFFSET`), ETF (`mmETF_*_OFFSET`), STM (`mmSTM_*_OFFSET`), SPMU (`mmSPMU_*_OFFSET`), and BMON (`mmBMON_*_OFFSET`).
  - Generic unlock aliases: `mmCORESIGHT_UNLOCK_REGISTER_OFFSET` and `mmCORESIGHT_UNLOCK_STATUS_REGISTER_OFFSET`, both mapped to STM lock access/status offsets and reused across unit types.
- Dependencies:
  - Requires generated Gaudi2 register definitions from `gaudi2_masks.h` -> `asic_reg/gaudi2_regs.h`.
  - Includes public CoreSight enum definitions from `../include/gaudi2/gaudi2_coresight.h` and private ASIC constants from `gaudi2P.h`.
- Integration role: this file is the abstraction layer that makes the large base-address arrays in `gaudi2_coresight.c` workable; the C code never hardcodes raw offsets.
- Risks:
  - Every offset assumes register layouts are identical across all instances of a component class; any block-specific layout deviation would cause incorrect MMIO.
  - The representative register chosen is usually DCORE0/TPC0-based, so regenerated hardware headers must preserve structural equivalence.
- Study notes: treat this as generated-layout glue, not policy. The interesting behavior lives in the C file; this header just establishes address arithmetic.

## `sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2_masks.h`
- Purpose: collects convenience masks and bit encodings for common Gaudi2 control/status registers, especially queue-manager, MMU, sync-manager, PCIe, MME, TPC, CGM, and ROT paths.
- Important symbols/config:
  - Queue-manager presets: `QMAN_GLBL_ERR_CFG_*`, `QMAN_MAKE_TRUSTED`, `QMAN_ENABLE`, `PDMA0_QMAN_ENABLE`, `PDMA1_QMAN_ENABLE`, stop/flush masks.
  - Idle-state masks: `QM_IDLE_MASK`, `QM_ARC_IDLE_MASK`, `MME_ARCH_IDLE_MASK`, `TPC_IDLE_MASK`, `CGM_IDLE_MASK`.
  - MMU/security helpers: `MMU_STATIC_MULTI_PAGE_SIZE_HOP4_PAGE_SIZE_MASK`, `STLB_HOP_CONFIGURATION_ONLY_LARGE_PAGE_MASK`, `AXUSER_HB_SEC_*`, `MMUBP_ASID_MASK`.
  - Misc hardware bits: `SM_CQ_L2H_*`, `ROT_MSS_HALT_*`, sync-manager SOB sign bits, PCIe interrupt and MSI-X address-match masks.
- Dependencies: entirely built on generated register-field names from `../include/gaudi2/asic_reg/gaudi2_regs.h`; several macros rely on Linux helpers like `GENMASK`, `BIT`, and `REG_FIELD_MASK`.
- Integration role:
  - Supplies reusable bit encodings for the rest of the Gaudi2 driver. In this subset, `gaudi2_coresight.c` uses `MMUBP_ASID_MASK` when programming PSOC trace AXUSER fields.
  - Encapsulates low-level register-field packing so call sites stay readable.
- Risks:
  - These are hand-composed masks over generated shift/mask constants; if the underlying register definitions change, stale composites will compile but misprogram hardware.
  - Some macros encode policy, not just fields, for example “trusted” or “enable” presets; callers must know the semantic assumptions baked into them.
- Study notes: separate “field extraction helpers” from “full preset values.” The latter are more brittle because they assume desired mode, not just bit placement.
