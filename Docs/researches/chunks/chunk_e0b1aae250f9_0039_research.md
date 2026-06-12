# Chunk Research: chunk_e0b1aae250f9_0039

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 93521-95940

## Scope

This chunk is a generated-style slice of the DCN 4.1.0 shift/mask header. It defines bit-field preprocessor constants for DPCSSYS CR1 raw lane digital PCS/PMA/FSM/IRQ/TX/RX control registers. There are no functions, structs, enums, storage objects, or executable C statements in this range.

The range contains 2,147 `#define` lines grouped by 273 register comments. Of those defines, 1,072 are `__SHIFT` constants and 1,075 are `_MASK` constants. All visible symbols are for `DPCSSYS_CR1_RAWLANE*`: 909 defines for raw lane 0, 962 for raw lane 1, and 276 for the beginning of raw lane 2.

The chunk starts in the middle of `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN`, covers the remainder of raw lane 0, covers a complete repeated raw lane 1 block, and ends after `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_RX_EQ_DELTA_IQ_OVRD_IN`.

## APIs And Data Defined

This header exports C preprocessor constants used by AMD display code to manipulate hardware register fields:

- `DPCSSYS_CR1_RAWLANE<n>_<REGISTER>__<FIELD>__SHIFT`: bit offset for a field within a 16-bit register.
- `DPCSSYS_CR1_RAWLANE<n>_<REGISTER>__<FIELD>_MASK`: mask for the same field.

Major visible register families:

- PCS transmit-side control and handshake fields: `TX_PCS_IN`, `TX_OVRD_OUT`, `TX_PCS_OUT`, plus lane 1 and lane 2 `TX_OVRD_IN`, `TX_OVRD_IN_1`, and `TX_OVRD_IN_2`. These cover reset, request, power state, low-power detect, width/rate, MPLL selection/enables, master MPLL state, detect-RX request/result, VBOOST/IBOOST, beacon, TX main/pre/post cursor values, transmit data enable, loopback, data swap, and clock-sync override fields.
- PCS receive-side override/control/status fields: `RX_OVRD_IN`, `RX_OVRD_IN_1` through `_3`, `RX_PCS_IN` through `_4`, `RX_OVRD_OUT`, `RX_PCS_OUT`, `RX_ADAPT_ACK`, `RX_ADAPT_FOM`, `RX_TXPRE_DIR`, `RX_TXMAIN_DIR`, `RX_TXPOST_DIR`, `RX_EQ_DELTA_IQ_OVRD_IN`, `RX_EQ_OVRD_IN_1`, `RX_EQ_OVRD_IN_2`, and `RX_PH2_CAL`. These cover RX rate/width/power state, reset/request overrides, LOS threshold, AFE/DFE adaptation controls, continuous adaptation/off-cancel controls, CDR VCO/ref load values, equalizer tap/gain/boost/pole settings, adaptation acknowledge/FOM readback, TX-pre/main/post direction feedback, phase-2 calibration, and RX data enable controls.
- Lane metadata and reserved registers: `LANE_NUMBER`, `RESERVED_1`, and `RESERVED_2` define lane identification and full-width reserved register masks.
- ATE override registers: `ATE_OVRD_IN`, `PCS_XF_ATE_RX_OVRD_IN`, `PCS_XF_ATE_TX_OVRD_IN`, `PCS_XF_ATE_TX_OVRD_IN_1`, and additional ATE RX override registers define production/test override fields for RX/TX resets, requests, adaptation enables, data enables, TX cursor values, IBOOST/VBOOST, MPLL selection/enables, equalization controls, CDR load values, power state, rate/width, and related enable bits.
- FSM and calibration/status registers: `DIG_FSM_FSM_OVRD_CTL`, `MEM_ADDR_MON`, `STATUS_MON`, `FAST_RX_*`, `FAST_SUP`, `FAST_TX_*`, `CMNCAL_MPLL_STATUS`, `FAST_FLAGS`, `CR_LOCK`, `TX_DCC_FLAGS`, `TX_DCC_STATUS`, `FSM_OCLA`, `TX_EQ_UPDATE_FLAG`, `CMNCAL_RCAL_STATUS`, and `RX_IQ_PHASE_OFFSET`. These expose finite-state-machine override controls, memory/status monitoring, fast calibration state encodings, MPLL/RCAL state, data-clock-correction state, clock-recovery lock, and observable debug/status fields.
- IRQ control fields: `RESET_RTN_REQ`, RX reset/request/rate/pstate/adapt/phase-2-cal/loopback IRQ and clear registers, TX reset/request IRQ and clear registers, `DCC_ONDMD_IRQ`, and `IRQ_MASK` / `IRQ_MASK_2`. These provide per-lane interrupt status, clear, and mask bit layouts.
- PMA transfer/interface fields: `DIG_PMA_XF_LANE_OVRD_IN`, `LANE_OVRD_OUT`, `SUP_OVRD_IN`, `SUP_PMA_IN`, `SUP_PMA_IN_1`, `TX_OVRD_OUT`, `TX_PMA_IN`, `RX_OVRD_OUT`, `RX_PMA_IN`, `LANE_RTUNE_CTL`, `MPHY_OVRD_IN`, `MPHY_OVRD_OUT`, and `RX_ADAPT_OVRD_OUT`. These cover lane transfer handshakes, PMA-side rate/width/power state, MPLL/PHY controls, TX/RX data enable/status, termination tune controls, MPHY override fields, and RX adaptation outputs.
- TX/RX lane-local control blocks: `DIG_TX_CTL_*` and `DIG_RX_CTL_*` expose FSM control, TX clock/DCC status, OCLA/UPCS debug, RX LOS mask control, RX data enable override control, off-cancel/continuous adaptation status, and RX FSM configuration.

Lane 1 is the most self-contained part of this range: it starts at `DPCSSYS_CR1_RAWLANE1_DIG_PCS_XF_TX_OVRD_IN` and proceeds through `DPCSSYS_CR1_RAWLANE1_DIG_PCS_XF_TX_OVRD_IN_2`, matching the broad lane-0 structure and leading into the lane-2 repeat. Lane 2 is only partially visible.

## Control Flow

There is no runtime control flow. This chunk has no branches, loops, function calls, inline helpers, preprocessor conditionals, or include-guard logic. The only ordering is generated register-map order:

1. Finish an already-open raw lane 0 PCS TX input register.
2. Define raw lane 0 PCS RX/TX, FSM, IRQ, PMA, TX control, RX control, ATE, and late PCS override field layouts.
3. Define the same raw lane 1 register-family sequence from TX overrides through late PCS override fields.
4. Start the raw lane 2 sequence and continue through RX equalizer delta-I/Q override fields.

Runtime sequencing, register polling, write ordering, and interrupt handling live in consumers that include this header and use these masks with register access helpers.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, mutate driver structures, read hardware, write hardware, take locks, or register callbacks.

The constants indirectly affect hardware state when used by AMDGPU/DC display register access code. Incorrect values here would shift or mask the wrong bits inside DPCSSYS CR1 raw lane registers, affecting link bring-up, TX/RX reset/request handshakes, rate/width/power-state programming, MPLL selection, RX CDR load programming, adaptation/calibration flows, equalization, IRQ masking/clearing, lane loopback/data enables, and ATE/diagnostic override behavior.

Most visible masks are 16-bit values with `L` suffixes. Reserved fields are explicitly represented, commonly covering the unused high bits of each 16-bit register. Multi-bit fields include rate/width/pstate, VCO/ref load values, equalizer gains/taps/boosts, FSM state encodings, IRQ masks, TX cursor values, and PMA/MPHY tuning controls.

## Dependencies

Visible and inferred dependencies:

- Matching offset/address definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this chunk only defines field positions and masks, not register addresses.
- Consumers depend on AMD display register helper macros that combine register offsets with `__SHIFT` and `_MASK` symbols for read-modify-write operations.
- The macro namespace and register naming convention must stay synchronized with generated ASIC register metadata. The source alone does not prove silicon semantics such as read-only, write-one-to-clear, timing requirements, or reset values.
- Driver code that manages DisplayPort/USB-C PHY lanes, link training, RX adaptation, DPCS/PMA handshakes, IRQ service, diagnostics, and ATE paths may include or indirectly consume these definitions.
- Cross-lane code likely assumes the raw lane blocks are structurally repeated; lane-indexed tables or macro expansion can rely on the `RAWLANE0`, `RAWLANE1`, `RAWLANE2` naming and matching field layouts.

## Risks And Invariants

- Boundary risk: line 93521 starts inside `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN`; the `RESET`, `REQ`, and `PSTATE` shift definitions at lines 93518-93520 are outside this chunk, while their masks are inside this chunk.
- Boundary risk: line 95940 ends at the final mask for `DPCSSYS_CR1_RAWLANE2_DIG_PCS_XF_RX_EQ_DELTA_IQ_OVRD_IN`; the next raw lane 2 registers, beginning with TX/RX termination control override/input and RX EQ override blocks, are outside this chunk.
- Every field should have a consistent shift/mask pair. The overall count mismatch in this chunk, 1,072 shifts versus 1,075 masks, is explained by the mid-register start; consumers need the adjacent chunk to see all pairs in context.
- Register definitions are highly repetitive across raw lanes. A generation or copy error can be hard to notice because lane names and field names differ only by numeric lane index and suffix.
- Reserved masks are part of the generated ABI surface. Consumers should avoid writing reserved bits unless hardware documentation explicitly allows it.
- IRQ clear and mask fields are adjacent to similarly named status fields. Misusing a `_CLR`, `_IRQ`, or `_IRQ_MASK` macro could leave interrupts stuck, clear the wrong status, or suppress lane events.
- ATE and override-enable fields can bypass normal hardware/FSM control. Incorrect masks for enable bits can force resets, requests, data enables, MPLL state, or adaptation controls unexpectedly.
- RX calibration/equalization fields include analog tuning values such as CDR load, EQ gains/taps, boost, pole, phase-2 calibration, and delta-I/Q. Wrong bit positions could cause link instability rather than an obvious software fault.
- PMA and PCS fields describe handshakes between digital PCS/FSM logic and physical analog PMA/MPHY logic. A correct register offset with an incorrect field mask is still enough to break lane startup or power transitions.

## Unresolved Cross-Chunk References

- The complete start of `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_TX_PCS_IN` is in the previous chunk, including its comment and the first three shift definitions.
- Earlier raw lane 0 TX override input registers are before this range; this chunk only includes their later continuation through lane-0 PCS/FSM/IRQ/PMA/TX/RX/ATE blocks.
- The rest of raw lane 2 after `RX_EQ_DELTA_IQ_OVRD_IN` is in the next chunk, including termination control, RX EQ override, RX phase-2 calibration, FSM, IRQ, PMA, TX/RX control, and ATE blocks.
- Raw lanes beyond lane 2 are not visible in this range; whether lane 3 and later repeat this exact structure must be confirmed in following chunks.
- Field access semantics such as read-only status, write-one-to-clear behavior, side effects, reset defaults, and required polling delays are not represented in this header slice and must be resolved from consumer code or hardware register documentation.
- The matching offset header and any generated register lists are outside this chunk, so this report cannot verify that these field layouts are paired with the correct register addresses.
