# Chunk Research: chunk_8727e766fff9_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 17799-20329

## Scope

This chunk is a middle slice of the generated NBIO 7.9.0 register field mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, include-guard boundaries, or C declarations are visible in this range.

The visible API is 2,123 `#define` entries using the AMD register-header convention: `REGISTER__FIELD__SHIFT` names the field low-bit position, and `REGISTER__FIELD_MASK` names the packed mask. Consumers combine these with matching register offset macros from `nbio_7_9_0_offset.h`.

The chunk starts inside the `AID2_XCC0_VF5_BASE_ADDR` field block; its comment heading is immediately before the requested range. It ends at the completed `BIF_BX1_NBIF_GFX_ADDR_LUT_15__ADDR_MASK` macro, just before the next `BIF_BX1_VF_REGWR_EN` block.

## APIs And Data Defined

The chunk exports compile-time bit layout metadata for several NBIO/BIF/RCC register families:

- AID/XCC/PF/VF base-address windows: visible `AID*_VF6_BASE_ADDR`, `AID*_VF7_BASE_ADDR`, `AID*_XCC*_VF5/6/7_BASE_ADDR`, `AID0_NBIF/ATHUB/IH/HDP_VF5/6/7_BASE_ADDR`, and `AID*_PF_BASE_ADDR` families. Most use a 16-bit base-address mask; the visible `AID0_XCC0_VF6_BASE_ADDR` and `AID0_XCC0_VF7_BASE_ADDR` fields use a 17-bit `0x0001FFFFL` mask.
- RRMT, doorbell access, scratch, interrupt line, and outstanding-VC fields: `NBIF_RRMT_CNTL`, `BIFC_DOORBELL_ACCESS_EN_PF/VF0..VF7`, `MISC_SCRATCH`, `INTR_LINE_POLARITY`, `INTR_LINE_ENABLE`, and `OUTSTANDING_VC_ALLOC`.
- BIFC transaction, error, arbitration, PASID, SDP, ATHUB, and performance controls: `BIFC_MISC_CTRL0/1`, BME and RCCBIH BME error logs, DMA attribute override registers for device functions F0-F7, DMA attribute control, dummy BME response status, THT/HST/GSI controls, PASID check/status/error fields, ATHUB action controls, and MMIO/DMA performance counter controls and low/high counter-value registers.
- NBIF power, clock, virtual-wire, and timeout control fields: `NBIF_PGMST_CTRL`, `NBIF_PGSLV_CTRL`, `NBIF_PG_MISC_CTRL`, `NBIF_MGCG_CTRL_LCLK`, `NBIF_DS_CTRL_LCLK`, `NBIF_PWRBRK_REQUEST`, SMN/SDP virtual-wire value-change disable/reset/trigger controls, SHUB timeout detection, and sync-flood control/status fields.
- GMI, SMN, and self-ring fields: GMI WRR weight and pool-credit allocation registers, SMN master endpoint controls, self-ring buffer/vector controls, and doorbell/RAS interrupt client IDs.
- PCIe/RCC downstream, downstream-port, endpoint, and root-complex fields across address blocks `aid_nbio_nbif0_rcc_dwn_dev0_BIFDEC1`, `aid_nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`, `aid_nbio_nbif0_rcc_ep_dev0_BIFDEC1`, and `aid_nbio_nbif0_rcc_dev0_BIFDEC1`. These cover PCIe control/status, straps, error controls, link speed/control, LTR, DPA capability and substate power allocation, bus numbers, peer ranges, config apertures, XDMA, feature controls, requester ID restore, margin parameters, and payload/read-request sizing fields.
- `BIF_BX1` system and BIF decoder fields: indexed PCIe access registers, BIOS/SBIOS/driver/firmware scratch banks, MMIO register CAM address/remap tables, PF1 indirect MM index/data fields, reset, interrupt, bus, clock-request pad, doorbell, BACO, memory type, FB enable, and transaction-pending status fields.
- `BIF_BX1_NBIF_GFX_ADDR_LUT_CNTL` and `BIF_BX1_NBIF_GFX_ADDR_LUT_0` through `BIF_BX1_NBIF_GFX_ADDR_LUT_15`, defining LUT enable/MSI/broadcast control and 24-bit address payload fields.

Many blocks are intentionally instance-patterned by AID, XCC, VF, PF, PCIe function, scratch index, LUT index, or DPA substate. The suffixes are part of the macro API because driver helpers and generated tables may paste exact register and field tokens.

## Control Flow

There is no runtime control flow in this chunk. It affects control flow indirectly when AMDGPU/NBIO code uses the macros to build or decode register values.

Typical consuming flow:

1. NBIO 7.9 code includes `nbio_7_9_0_offset.h` for register offsets and `nbio_7_9_0_sh_mask.h` for field shifts and masks.
2. Driver code uses helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, `WREG32_SOC15_EXT`, `WREG32_FIELD15_PREREG`, and `RREG32_SOC15` to compose, write, read, or update hardware register values.
3. The field masks in this chunk determine which bits are preserved, inserted, tested, cleared, or interpreted by those helpers.

Visible consumers of the NBIO 7.9.0 header pair include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` and `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`. The executable logic, including doorbell setup, aperture enablement, revision detection, memory access enablement, and RAS interrupt registration, is outside this chunk.

## State And Data Effects

The chunk itself has no mutable software state and performs no reads or writes. Its constants describe mutable hardware state exposed through NBIO/BIF/RCC registers:

- Address translation and isolation state for AID, XCC, PF, VF, NBIF, ATHUB, IH, and HDP base-address regions.
- Doorbell access masks for PF and VFs, doorbell interrupt/monitor control, and BIF self-ring/RAS interrupt routing fields.
- PCIe/root-complex state including endpoint/downstream error reporting, link control, LTR, DPA power allocation, bus/devfunc lists, payload sizing, requester IDs, config aperture sizing, and peer register/framebuffer ranges.
- Error detection and clearing state for BME, atomic, DMA, PASID, SHUB timeout, RAS, ATHUB, and doorbell interrupt events.
- NBIF clock/power state for power gating, deep sleep, MGCG/FGCG, BACO entry/exit timers, power-break requests, and reset control.
- Transaction and performance state for outstanding VC allocation, DMA/MMIO counters, arbitration, pool credits, GMI WRR weights, SDP disconnect hysteresis, and transaction-pending flags.
- Scratch and indirect-index/data registers used as firmware, BIOS, driver, or indexed access mailboxes.

The main data effect is therefore compile-time: if a consumer uses the correct macro name, it receives the ASIC-specific bit position and mask needed to program NBIO 7.9.0 hardware.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`; this chunk supplies only field masks and shifts, not MMIO offsets or base-index values.
- Direct NBIO 7.9 consumers found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` and `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`.
- The macros rely on common AMDGPU register helper conventions that paste `REGISTER` and `FIELD` tokens into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
- IRQ source IDs used alongside these registers come from `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/nbio/irqsrcs_nbif_7_4.h`.
- Nearby generated NBIO/NBIF headers such as `nbio_7_0_sh_mask.h`, `nbio_7_2_0_sh_mask.h`, and `nbif_6_3_1_sh_mask.h` contain similar register families, but the values in this file are the NBIO 7.9.0 hardware contract and should not be substituted from another generation.

## Risks And Invariants

- Numeric fidelity is the critical invariant. A one-bit error in a shift or mask can silently alter the wrong hardware field during MMIO updates.
- Macro spelling is API surface. Token-pasting helpers and generated register tables can break at compile time if a register or field macro is renamed, even if the numeric value is unchanged.
- Repeated instance blocks must remain aligned. AID, XCC, VF, PF, PCIe function, scratch, DPA substate, and LUT suffixes identify distinct hardware state; copying a mask to the wrong suffix would compile but program the wrong target.
- Full-register masks such as `0xFFFFFFFFL` are intentional for scratch, indexed-data, counter, and address payload fields. Consumers must not assume every field is narrow.
- Some fields have ASIC-specific widths that differ from neighboring instances, for example the visible `AID0_XCC0_VF6_BASE_ADDR` and `AID0_XCC0_VF7_BASE_ADDR` 17-bit masks among mostly 16-bit base-address fields.
- Error-log blocks commonly pair status bits in low positions with clear bits in high positions. Treating both halves as ordinary persistent status fields could create write-one-to-clear mistakes in consumers.
- This is generated-style hardware data. Manual edits risk divergence from the authoritative register database and from the corresponding offset header.
- The requested range is not a standalone header: it starts mid-register group and ends immediately before another group.

## Unresolved Cross-Chunk References

- The `AID2_XCC0_VF5_BASE_ADDR` comment heading and neighboring VF5 base-address macros are before line 17799; this chunk starts with that register's visible shift/mask definitions.
- The `BIF_BX1_VF_REGWR_EN` register-write enable block begins after line 20329 and is outside this chunk.
- Earlier and later parts of `nbio_7_9_0_sh_mask.h` contain the include guard, other NBIO/BIF/RCC register groups, MSI-X/vector tables, and the closing `#endif`.
- Absolute register addresses and base-index selectors are outside this file in `nbio_7_9_0_offset.h`; they cannot be derived from this chunk alone.
- The runtime paths that decide when to program RRMT, doorbell access, PCIe/RCC, BACO, power-gating, virtual-wire, performance-counter, timeout, and LUT registers are outside the requested range.
- The generator or source hardware register database for NBIO 7.9.0 is not visible here, so the reason for ASIC-specific width differences, reserved gaps, and repeated register shapes remains external.
