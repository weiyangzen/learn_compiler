# Chunk Research: chunk_75ab60699028_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 66461-68826

## Scope

This chunk is a generated NBIO 6.1 shift/mask header slice for `DWC_E12MP_PHY_X4_NS_X4_1` PHY lane registers. It contains C preprocessor constants only; there are no functions, structs, enums, conditionals, loops, allocations, or direct MMIO operations in the chunk itself.

The requested range starts inside the `LANE1_DIG_ASIC_RX_OVRD_IN_1` register field list, covers a large run of Lane1 digital and analog PHY fields, then starts the equivalent Lane2 digital PHY sequence. It ends inside `LANE2_DIG_RX_CDR_CDR_CTL_0`, before that register's final masks.

Within the requested range there are 2,153 `#define` directives: 1,077 `__SHIFT` constants and 1,076 `_MASK` constants. The mismatch is caused by chunk boundaries cutting through registers. There are 213 visible register comment anchors.

## APIs And Data Defined

The exported API is the generated AMD register-field macro convention:

- `DWC_E12MP_PHY_X4_NS_X4_1_<REGISTER>__<FIELD>__SHIFT`: bit offset for a field.
- `DWC_E12MP_PHY_X4_NS_X4_1_<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Visible Lane1 register families include:

- `LANE1_DIG_ASIC_*`: lane, TX, RX, RX equalization, RX CDR/VCO, override input/output, ASIC input/output, ACK/status, loss-of-signal, adaptation status, TX/RX request/reset/data/loopback, P-state/rate/width, and TX cursor/equalization fields.
- `LANE1_DIG_TX_*`: TX power-control P-state definitions for P0, P0S, P1, and P2; TX power-up timing registers; and TX LBERT control.
- `LANE1_DIG_RX_PWRCTL_*`: RX power-control P-state definitions for P0, P0S, P1, and P2; RX power-up timing; and RX analog adaptation enable.
- `LANE1_DIG_RX_VCOCAL_*`: RX VCO calibration controls, timing, and status, including frequency tune, reset, continuous calibration, done, counter, and up/correct indications.
- `LANE1_DIG_RX_CDR_*` and `LANE1_DIG_RX_DPLL_*`: CDR phase-detector, SSC count, integral/proportional gain, VCO load reference, CDR state/status, and DPLL frequency/bound fields.
- `LANE1_DIG_RX_ADPTCTL_*`: RX adaptation configuration, resets, attenuator/VGA/CTLE/DFE tap status, slicer controls, VDAC offsets, error/bypass offsets, statistic match/control/sample/counter fields, and calibration comparator clock control.
- `LANE1_DIG_ANA_*`: digital-visible analog override outputs and analog status for TX and RX, including TX term/equalization, RX control/power/VCO/DAC/AFE/CTLE/scope/slicer/IQ/calibration controls.
- `LANE1_ANA_*`: analog TX/RX measurement and override fields for TX power, alternate bus, ATB, VBOOST, termination code, IBOOST, TX clock/misc, RX DCC/power/CDR/term/slicer/ATB/calibration/misc blocks.

Visible Lane2 register families include:

- `LANE2_DIG_ASIC_*`: lane override, TX/RX override, ASIC input/output, equalization, CDR/VCO, ACK/status, LOS, loopback, request/reset/data, rate/width/P-state, and cursor fields.
- `LANE2_DIG_TX_*`: TX P-state, power-up timing, and LBERT control fields.
- `LANE2_DIG_RX_PWRCTL_*`: RX P-state, power-up timing, and RX adaptation enable fields.
- `LANE2_DIG_RX_VCOCAL_*`: RX VCO calibration control, timing, and status fields.
- `LANE2_DIG_RX_RX_ALIGN_XAUI_COMM_MASK`, `LANE2_DIG_RX_LBERT_*`, and the beginning of `LANE2_DIG_RX_CDR_CDR_CTL_0`.

Most masks are 16-bit-style field masks with an `L` suffix, such as `0x0001L`, `0x00F0L`, `0xFF00L`, or `0xFFFFL`. Reserved and `NC*` fields are defined alongside functional fields, so consumers can preserve or intentionally address full register layouts.

## Control Flow

There is no direct runtime control flow in this chunk. These constants affect control flow indirectly when included by AMDGPU or power-management code and used through register helper macros.

The typical consuming flow is:

1. A source file includes `nbio_6_1_offset.h`, `nbio_6_1_sh_mask.h`, and sometimes `nbio_6_1_default.h`.
2. Driver code names a register and field through helpers such as `REG_SET_FIELD`, `WREG32_FIELD15`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE`, or `WREG32_PCIE`.
3. The preprocessor resolves the generated shift and mask constants for packing, unpacking, or read-modify-writing hardware register values.
4. Hardware state changes or is observed through NBIO, PCIe, BIF, mailbox, doorbell, interrupt, and PHY-related registers.

For this chunk's `DWC_E12MP...` lane fields specifically, the visible source tree does not show direct non-header C references. The definitions still form part of the NBIO 6.1 generated register-field contract and pair with default-value macros in `nbio_6_1_default.h`.

## State And Data Effects

The chunk has no software-owned mutable state. It describes hardware state layouts for a PCIe/PHY lane block.

Important hardware state categories represented here include:

- Lane override state: explicit override values and enable bits for lane, TX, RX, equalization, VCO load, RX CDR, loopback, termination, LOS, and analog controls.
- TX datapath state: reset, invert, data enable, request/ACK, low-power detect, P-state, rate, width, MPLL select, receiver detect, beacon, boost, and pre/main/post cursor fields.
- RX datapath state: reset, invert, data enable, request/ACK, P-state, rate, width, divide clock enable, analog AFE/DFE adaptation, CDR tracking, CDR SSC, alignment, clock shift, LOS threshold/filtering, and termination mode.
- Power sequencing state: TX/RX P-state power-control fields and power-up timing controls for analog blocks, CDR, deserializer, VCO, clocks, and fast/skip wait options.
- Calibration and adaptation state: RX VCO calibration control/status, DPLL frequency and bounds, RX adaptation knobs, DFE tap status, slicer offsets, statistic counters, match controls, and calibration comparator clock controls.
- Analog override/measurement state: TX/RX analog power, termination, equalization, ATB measurement, VBOOST/IBOOST, DAC, CTLE, scope, IQ phase/sense, calibration muxes, and analog status.

Many fields are paired as value-plus-enable or status-plus-control fields. Correct behavior depends on consumers setting the value field and its override/enable bit coherently, and on treating status/ACK fields according to hardware semantics not encoded by this header.

## Dependencies

Direct include sites for `nbio_6_1_sh_mask.h` in this repository are:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`

The companion generated headers are:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`, which contains defaults for many visible `DWC_E12MP...` lane registers.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`, which supplies NBIO register offsets for many other NBIO 6.1 registers included by the same C users.

Runtime access depends on AMD register helper conventions and SOC15/PCIE accessors. `nbio_v6_1.c` uses this generated field namespace for NBIO/BIF/PCIE setup such as HDP flush controls, memory-size reads, doorbell aperture/range setup, interrupt control, PCIE clock/power features, LTR, and ordering/configuration fields. `mxgpu_ai.c` uses the same include set for SR-IOV mailbox register access and interrupt enables.

## Risks And Invariants

- Numeric fidelity is the core invariant. Any incorrect shift or mask can compile cleanly while programming the wrong PHY bit.
- The chunk is heavily repetitive across lanes and register families. Generator drift or copy errors between Lane1 and Lane2 would be hard to catch from C compilation alone.
- Reserved and `NC*` masks are present. Consumers should avoid clobbering reserved bits unless an authoritative hardware sequence requires it.
- Override/value pairs are risky: setting a value without its enable bit may have no effect, while leaving an override enabled can force PHY behavior beyond the intended sequence.
- RX CDR, VCO calibration, DPLL, termination, and analog power fields are link-critical. Bad field definitions can cause training failures, unstable links, lost receiver detect, or power-state transition failures.
- Status, ACK, and counter fields need correct directionality. Treating a status bit as writable control, or an ACK/clear bit as passive status, can lose events or leave stale hardware state.
- This file is generated hardware ABI data. Manual edits should be treated as hardware-contract changes and validated against the authoritative register database.

## Unresolved Cross-Chunk References

- Line 66461 starts after the `LANE1_DIG_ASIC_RX_OVRD_IN_1__RX_REF_LD_VAL__SHIFT` field and the register comment at lines 66459-66460, so the first visible register is incomplete.
- The preceding `LANE1_DIG_ASIC_RX_OVRD_IN_0` register and the start of the Lane1 ASIC override sequence are in the previous chunk.
- Line 68826 ends before `LANE2_DIG_RX_CDR_CDR_CTL_0__DTB_SEL_MASK` and `LANE2_DIG_RX_CDR_CDR_CTL_0__RESERVED_15_11_MASK` at lines 68827-68828, so the final visible register is incomplete.
- The next chunk continues with `LANE2_DIG_RX_CDR_CDR_CTL_1` and likely the rest of Lane2 RX CDR, DPLL, adaptation, analog, and later lane/register families.
- Exact address mapping for these `DWC_E12MP...` field names is not visible in `nbio_6_1_offset.h` under the same symbol spelling in this repository slice; address/register access semantics may come from another generated path, indirect register mechanism, firmware tables, or unused generated coverage.
- Reset values are visible in `nbio_6_1_default.h`, but field access permissions, write-one-to-clear behavior, programming order, timing requirements, and side effects are not encoded in this chunk.
