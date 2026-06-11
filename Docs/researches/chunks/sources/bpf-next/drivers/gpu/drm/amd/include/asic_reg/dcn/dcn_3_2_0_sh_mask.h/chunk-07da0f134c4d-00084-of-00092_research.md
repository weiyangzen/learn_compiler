## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 ASIC register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for C20 PHY CR4 lane RX/TX control, calibration, adaptation, status, interrupt, PCS/PMA/FW interface, and analog override registers. Each register block is introduced by a `//REGISTER_NAME` comment, followed by `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.

Important visible symbol groups:

- `C20_PHY_CR4_LANE3_DIG_ASIC_RX_OVRD_EQ_IN_*`: RX equalization override fields for DFE taps, IQ, AFE bias, CTLE zero/offset, and override-enable bits.
- `C20_PHY_CR4_LANE3_DIG_RX_PWRCTL_*`: RX power-state configuration for `P0`, `P0S`, `P1`, `P2`, power-up timing, RX control, and power/status FSM state.
- `C20_PHY_CR4_LANE3_DIG_RX_VCOCAL_*`: RX VCO calibration control, timing, and status fields including VCO reset, continuous calibration, tune values, counters, FSM state, and calibration-done bits.
- `C20_PHY_CR4_LANE3_DIG_RX_CDR_*`: clock-data recovery control/status, SSC on/off counters, DPLL gain override, DPLL frequency and bounds.
- `C20_PHY_CR4_LANE3_DIG_RX_ADPTCTL_*`: RX adaptation configuration/status for ATT, VGA, CTLE, DFE taps 1-5, slicer controls, DCC offsets, SSM search, reset, fast flags, and threshold/saturation parameters.
- `C20_PHY_CR4_LANE3_DIG_RX_STAT_*`: statistics/sample counters, pattern match controls, counter enables, freeze controls, stop/load values, and comparator clock configuration.
- `C20_PHY_CR4_LANE3_DIG_ANA_XF_RX_*`: analog RX override/status/control registers for power, clocks, VCO, calibration muxes, DAC controls, AFE overrides, slicer/IQC controls, loopback, termination, and analog CREG registers.
- `C20_PHY_CR4_RAWLANE0_DIG_TX_*` and `C20_PHY_CR4_RAWLANE0_DIG_RX_*`: raw lane 0 TX/RX PCS, FW, PMA, IRQ, and context configuration fields, including reset/request/ack handshakes, pstate, rate, width, loopback, recalibration, lane deskew, margining, and interrupt clear/status bits.

Dependencies are implicit: no includes, types, functions, or structs appear in this chunk. Consumers are expected to combine these macros with register read/modify/write helpers elsewhere, using masks and shifts to extract or compose hardware register values.

Integration role: this header is ABI/binary-tooling relevant because it encodes the hardware register layout. Driver code using these constants relies on exact bit positions and masks to program the AMD display PHY. The macros are likely paired with address-definition headers or generated register accessor tables not visible here.

Risks and notable irregularities:

- The chunk starts mid-definition (`_SHIFT 0xd`) and ends mid-file after `C20_PHY_CR4_RAWLANE0_DIG_RX_PCS_XF_CNTX_CFG_7__...`, so this is only a partial view.
- Most masks are 16-bit-width values with `L` suffix; callers must avoid assuming wider fields unless the corresponding register definition confirms it.
- Reserved fields are explicitly named and masked; writing through whole-register values without preserving reserved bits could be unsafe.
- Some generated names look suspicious or inconsistent, such as `RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN` inside a P2 register, `NUN_BIN_STEPS`, and `RTUNE_CLR` rather than a fully parallel `RTUNE_IRQ_CLR`. These may be hardware naming artifacts or generator typos, but consumers must use exact macro names.
- Override registers commonly pair a value bit/field with an `OVRD_EN` bit. Setting only the value without the enable bit will likely have no effect; setting enable bits accidentally can bypass normal firmware/PCS/PMA control paths.

Study notes: read these macros as register-field metadata, not executable logic. The naming hierarchy is the main map: `C20_PHY_CR4` domain, lane/rawlane, digital/analog block, sub-block, register, field. For driver work, trace call sites that use these exact macros to understand which fields are actively programmed versus merely generated hardware coverage.
