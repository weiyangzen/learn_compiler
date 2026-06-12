# Chunk Research: chunk_eddcd66ae321_0044

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 106475-108964

## Scope

This chunk is a generated AMD NBIO ASIC register field mask header section. It contains preprocessor-only register field metadata: each register comment is followed by `#define` symbols for field `__SHIFT` offsets and matching `_MASK` constants. There are no C functions, structs, enums, runtime branches, or storage definitions in this range.

The chunk defines about 2,016 macro lines across 468 register-comment groups. Most DWC PHY macros use 16-bit masks with an `L` suffix, while the KPFIFO/KPNP blocks in the middle use 32-bit masks.

## API Surface

The exported API is the macro namespace consumed by AMDGPU register-access code and generated register helpers. The primary macro forms are:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a named hardware field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for extracting or composing the field.

Major macro families visible in this line range:

- `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN5_B6_R21` through `...CMN5_B6_R31`, then `...CMN5_B7_R0` through `...CMN5_B7_R31`, and `...CMN6_B0_R0` through `...CMN6_B6_R31`: common memory data registers. Each exposes only `DATA` at shift `0x0` with mask `0xFFFFL`.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_*`: common control and PLL override fields for PHY instance `X4_2`, including `CMN_CTL`, MPLLA/MPLLB bandwidth override, SSC control override, and SSC enable override.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWLANEX_DIG_PCS_XF_*`: lane PCS transmit/receive override, PCS input/output, reset/request, link power-state, rate/width, master MPLL state, detect-RX, RX adaptation, RX LOS threshold, VCO/ref load, and TX preset/main/post direction fields.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWLANEX_DIG_FSM_*`: lane FSM override, memory/status monitor, fast-path calibration/adaptation/power-up controls, and common-calibration status fields.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWLANEX_DIG_AON_*`: always-on analog/digital lane state, including AFE/CTLE/VGA/DFE offset readbacks, phase adjustment, MPLL coarse tune, RTUNE values, adaptation results, fast flags, slicer controls, common-calibration status, and adaptation control registers.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWLANEX_DIG_IRQ_CTL_*`: RX interrupt status, clear, and mask fields for reset, request, rate, pstate, adaptation request, and adaptation disable events.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWLANEX_DIG_PMA_XF_*`: PMA lane/supervisor override input/output and PMA-side ACK/status fields, plus lane RTUNE request.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWLANEX_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX control FSM, clock, LOS-mask, RX data-enable override, off-cancel continuous status, and adaptation continuous status fields.
- `KPFIFO2_*`: address block `nbio_lcu_kpfifo_kpfifo2_kpfifo_dir`, including hardware revision ID, four per-lane primary TX FIFO control registers, and PCS/PMA soft reset.
- `KPNP_SNPS2_*`: address block `nbio_lcu_kpnp_kpnp2_kpnp_dir`, including hardware version/PHY info, lane ID, lane request/ack status, PMA control, PHY/lane soft reset, and reset-register behavior under DXIO PHY reset.
- `DWC_E12MP_PHY_X4_NS_X4_3_SUP_DIG_*`: start of the `X4_3` PHY supervisor digital address block, including IDCODE, refclk override, MPLLA/MPLLB override/ASIC input, supervisor override and status, level override, analog override outputs, MPLL power-control/calibration/status/timing/coarse-tune, and SSC phase/frequency macros.
- `DWC_E12MP_PHY_X4_NS_X4_3_SUP_ANA_MPLLA_*`: start of supervisor analog MPLLA macros for misc, override, ATB1, ATB2, and the beginning of ATB3.

## Control Flow

There is no executable control flow in this chunk. The effective control behavior comes from downstream code that reads/writes hardware registers with these masks and shifts.

The register groups imply several hardware flows:

- PLL override/configuration flow: common MPLLA/MPLLB bandwidth and SSC override macros in `X4_2`, and the more complete `X4_3_SUP_DIG_MPLLA/MPLLB_*` override, ASIC input, power-control, calibration, status, timing, coarse-tune, and SSC macros.
- Lane request/ack flow: PCS/PMA TX/RX request, reset, pstate, rate, width, ACK, and detrx fields define the bit-level interface between PCS, PMA, and lane FSMs.
- RX adaptation/calibration flow: RX override/input fields, FSM fast RX calibration/adaptation registers, AON adaptation result registers, and IRQ status/clear/mask macros expose a flow for requesting, observing, and acknowledging RX adaptation.
- Reset flow: `PHY_FUNC_RST`, KPFIFO PCS/PMA reset, KPNP PHY/lane soft reset, and reset-on-DXIO-PHY-reset fields provide multiple reset controls across different address blocks.

## State

No state is allocated by this header. The macros describe hardware state fields in MMIO/register space.

Important state categories represented here:

- Data-table state: common memory `DATA` fields for CMN5/CMN6 register banks.
- PLL and clock state: MPLLA/MPLLB enable, multiplier, bandwidth, divider clocks, SSC parameters, calibration, lock/power, and status fields.
- Lane link state: pstate, LPD, width, rate, MPLL selection/enables, reset/request/ack, detrx result, and lane number.
- RX analog/adaptation state: AFE/CTLE/VGA/DFE offsets, phase maps, adaptation tap values, slicer controls, RX LOS threshold, VCO/ref load values, FOM, and adaptation done flags.
- Interrupt state: RX IRQ latched status, clear bits, and mask bits.
- KPFIFO/KPNP state: FIFO lane setup, link IDs, FIFO depths/pointers/bypass/init/debug fields, lane request/ack bits, lane disable bits, PMA tuning controls, and reset controls.

## Dependencies

This chunk depends on the surrounding generated ASIC register header conventions:

- Register address macros are expected to be defined elsewhere, likely in the paired `nbio_6_1_d.h` or earlier/later sections of this same generated include tree. This chunk provides masks/shifts only.
- Downstream users must include this header before referencing the exact macro names.
- Register helper macros in AMDGPU typically combine a register field value with the corresponding `_MASK` and `__SHIFT`; this chunk assumes that convention but does not define helper APIs itself.
- Hardware interpretation depends on NBIO 6.1 and the Synopsys/DWC E12MP PHY register map. The comments preserve address-block boundaries for KPFIFO, KPNP, and the `X4_3` PHY supervisor map.

## Risks

- The line range begins inside a generated common-memory table at `...CMN5_B6_R21`; definitions for `R0` through `R20` are outside this chunk. Any per-bank summary must merge with the previous chunk to avoid presenting this bank as complete.
- The line range ends inside `DWC_E12MP_PHY_X4_NS_X4_3_SUP_ANA_MPLLA_ATB3`; only `force_fine_high` and `force_fine_low` shifts are visible here. Its remaining shifts and all masks are in the next chunk.
- Macro names are long and highly similar. Manual edits or consumers using string generation are vulnerable to off-by-one lane/register-bank errors, especially in CMN memory banks, KPFIFO lane 0-3 controls, KPNP lane 0-3 request/status/reset fields, and paired MPLLA/MPLLB blocks.
- Most DWC PHY masks in this chunk are 16-bit (`0xFFFFL` or narrower), but KPFIFO/KPNP masks are 32-bit. Consumers must not assume a uniform field width across the chunk.
- Several macros expose reserved bits. Downstream write paths should preserve reserved fields unless the hardware documentation says otherwise.
- Override enable/value pairs appear repeatedly, such as reset/request/adaptation/SSC/MPLL controls. Using a value bit without the corresponding override-enable bit, or vice versa, can produce no-op writes or force unintended hardware behavior.
- Status and clear registers are distinct in the IRQ block. Confusing `*_IRQ` with `*_IRQ_CLR` may either fail to clear an interrupt or clear it unexpectedly.

## Unresolved Cross-Chunk References

- Previous chunk: completes the earlier part of the `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN5_B6` table, at least `R0` through `R20`, before this chunk starts at `R21`.
- Next chunk: completes `DWC_E12MP_PHY_X4_NS_X4_3_SUP_ANA_MPLLA_ATB3` and likely continues the `SUP_ANA_MPLLA` analog register family.
- Register address definitions for all mask/shift macros are not in this chunk and must be resolved in the matching generated address header or adjacent generated source sections.
- Behavioral meaning of field values, valid enumerations, timing units, and reset side effects are not encoded here; those require hardware documentation or driver call sites that use these macros.
