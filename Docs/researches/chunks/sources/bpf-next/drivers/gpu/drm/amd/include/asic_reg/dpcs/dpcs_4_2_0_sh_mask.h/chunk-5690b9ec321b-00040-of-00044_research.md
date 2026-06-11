## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for DPCS 4.2.0, specifically a partial range of `DPCSSYS_CR4_RAWLANE*` definitions. It contains only C preprocessor constants: `__SHIFT` offsets and `MASK` values for 16-bit register fields, with no functions, types, includes, or executable logic visible.

Important symbol families visible here:

- `DPCSSYS_CR4_RAWLANE1_*`, `RAWLANE2_*`, and the beginning of `RAWLANE3_*`: repeated per-lane register field definitions.
- PCS/PMA transfer-control groups: `DIG_PCS_XF_*`, `DIG_PMA_XF_*`.
- TX/RX override and PCS/PMA input/output registers: `TX_OVRD_IN`, `TX_PCS_IN`, `TX_OVRD_OUT`, `RX_OVRD_IN`, `RX_PCS_IN`, `RX_OVRD_OUT`, etc.
- Calibration/adaptation fields: `RX_ADAPT_ACK`, `RX_ADAPT_FOM`, `RX_EQ_*`, `RX_PH2_CAL`, `FAST_RX_*`, `CMNCAL_*`, `TX_DCC_*`.
- FSM/debug/monitoring fields: `DIG_FSM_FSM_OVRD_CTL`, `MEM_ADDR_MON`, `STATUS_MON`, `OCLA`, `CR_LOCK`.
- IRQ state, clear, and mask fields: `DIG_IRQ_CTL_*`, including RX/TX reset/request/rate/pstate/adapt/phase-cal/loopback/DCC interrupts.
- Lane control and loopback fields: `LANE_NUMBER`, `LANE_RX2TX_*`, `LANE_TX2RX_*`, `LANE_RTUNE_*`, `MASTER_MPLL_LOOP`.

Dependencies are implicit: consumers need matching register address definitions from companion ASIC headers and AMDGPU register access helpers/macros elsewhere. This file provides field packing/extraction constants only. The repeated naming convention lets driver code combine a register address with `FIELD_MASK`, `FIELD_SHIFT`, or generated AMD macros to update individual hardware fields without hard-coded bit positions.

Integration role is low-level ABI/hardware interface metadata. These constants encode the hardware register contract for DisplayPort/PHY/DPCS lane programming, including power state, PLL selection, reset/request handshakes, equalization, adaptation, calibration shortcuts, PMA/PCS overrides, and interrupt control. Correctness matters because driver writes using these masks directly affect physical link bring-up and lane behavior.

Risks and caveats:

- The chunk starts mid-definition and ends truncated at `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_LANE_NUMBER__LANE_NUMB`, so file guards, provenance comments, earlier lane definitions, and later fields are unavailable here.
- Most masks are 16-bit-wide despite using `L` suffixed constants; callers must avoid assuming full 32-bit field occupancy.
- Reserved masks are explicitly defined. Driver code should generally preserve or avoid writing reserved bits unless hardware documentation says otherwise.
- RAWLANE1 and RAWLANE2 definitions are near-structural duplicates; copy/paste or generator drift across lanes would be hard to spot manually.
- Override-enable/value pairs are common. Setting an override value without the corresponding enable bit, or leaving enable bits asserted, can change hardware behavior unexpectedly.

Study notes: read these symbols as a hardware register map, not as business logic. The pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; multi-bit fields are encoded by mask width and shift. Good examples are `RATE`, `WIDTH`, `PSTATE`, `VCO_LD_VAL`, `REF_LD_VAL`, and IRQ mask fields. The repeated lane blocks indicate the same digital PCS/PMA control surface is instantiated per raw lane.
