## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU DRM ASIC register mask header for DPCS 4.2.0. It defines preprocessor constants for register bitfield shifts and masks, mainly for `DPCSSYS_CR3_LANE2_*` and the beginning of `DPCSSYS_CR3_LANE3_*`. The file is data/configuration rather than executable code: consumers combine `*_SHIFT` and `*_MASK` macros with MMIO register read/write helpers elsewhere.

Important symbol patterns:

- Every visible field follows `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Most registers appear to be 16-bit logical fields represented as `0x0000....L` masks.
- Lane 2 coverage is broad: TX power states and timing, DCC DAC control, TX clock alignment, TX/RX LBERT, RX power states, RX VCO calibration/status, CDR control/status, RX adaptation control/status, RX statistic counters/match controls, MPHY/PWM controls, and analog TX/RX override/status registers.
- Lane 3 begins with ASIC override/input/output registers, TX power/timing/DCC/clock/LBERT fields, RX statistic fields, and analog TX override/equalization fields before the chunk cuts off.
- TX pstate blocks repeat across `P0`, `P0S`, `P1`, and `P2`; `P2` uniquely includes `ALLOW_VBOOST`.
- RX adaptation symbols expose CTLE/VGA/ATT/DFE configuration, thresholds, adaptation status, slicer/DAC offsets, and reset controls.
- Debug/test-related fields include `LBERT`, `ATB`, `SCOPE`, `STAT_CNT_*`, match controls, calibration comparators, and override enables.

Dependencies visible in the chunk are only the C preprocessor. There are no includes, structs, functions, or inline helpers shown. Integration is by naming contract with AMDGPU register accessor code and companion offset headers: these macros encode hardware ABI bit positions, so exact names and values are the interface.

Risks:

- The chunk starts and ends mid-file, so include guards, license text, earlier lane/register definitions, and the tail of lane 3 are not visible.
- Reserved fields are explicitly maskable; driver code must avoid unintentionally writing reserved bits.
- Repeated lane/pstate blocks are easy to misuse by selecting the wrong lane or power state macro.
- Typos or hardware-preserved spellings such as `SHIFT_MASTER_LANE_ORVD_EN` should not be “cleaned up” casually because downstream code may depend on generated names.
- Mask/shift mismatches would directly corrupt hardware register programming; edits should be generated or checked against hardware specs.

Study notes: treat this file as authoritative register metadata, not business logic. To understand behavior, follow usages of these macros in AMDGPU DPCS/PHY programming code and compare with the corresponding address/offset header. The most useful reading strategy is by subsystem prefix: `TX_PWRCTL`, `RX_PWRCTL`, `RX_VCOCAL`, `RX_CDR`, `RX_ADPTCTL`, `RX_STAT`, and `DIG_ANA_*`.
