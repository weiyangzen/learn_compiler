# Chunk Research: chunk_f6566b5fef09_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 56758-59188

## Scope

This chunk is a generated AMD DCN 3.2.0 register shift/mask header segment. It contains only C preprocessor constants and register-name comments for C20 PHY CR0 common/lane hardware fields. There are no functions, types, variables, branches, loops, or executable statements in this range.

The range starts at the field definitions for `C20_PHY_CR0_SUP_DIG_MPLLA_BW_LOW_OVRD_IN`, omitting that register's comment at line 56757. It then covers a large `C20_PHY_CR0_SUP_DIG_*` supervisor/common PHY region, continues through `C20_PHY_CR0_RAWCMN_DIG_*` and `C20_PHY_CR0_RAWCMN_DIG_AON_*` common/AON fields, and ends inside the shift list for `C20_PHY_CR0_LANE0_DIG_ASIC_TX_OVRD_IN_0`.

## APIs And Data Defined

The exported API is a macro namespace for register bitfield packing:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit position.
- `<REGISTER>__<FIELD>_MASK` gives the mask for that field.

This slice defines 2,156 `#define` constants under 275 visible register comments. Major groups are:

- `C20_PHY_CR0_SUP_DIG_MPLLA_*` and `C20_PHY_CR0_SUP_DIG_MPLLB_*`: MPLL A/B override, VCO, spread-spectrum clocking, ASIC input mirror, divider clock input, calibration, power-control, tune, fractional/SSC status, and analog-transfer fields.
- `C20_PHY_CR0_SUP_DIG_SUP_*`, `ASIC_*`, `LVL_*`, and termination/RTUNE blocks: supervisor override inputs/outputs, ASIC input/output mirrors, level override state, TX/RX termination offsets, RTUNE configuration/status/set values, RTUNE term codes, fast flags, and clock/reset power-up timing fields.
- `C20_PHY_CR0_SUP_DIG_ANA_XF_*`: analog transfer status, override output, VREF control, MPLLA/MPLLB analog override, PMIX override, tune override, and analog CREG field definitions.
- `C20_PHY_CR0_RAWCMN_DIG_*`: raw common control, clock gating, MPLL configuration/input, ATE ALU control/address/data/flags/accumulator, firmware power-up/config/static status, asynchronous clock override, recalibration-bank override, fractional-update triggers, config master version, CTLE offset configuration, CREG access control, context restore/request controls, supervisor context config, and MPLLA/MPLLB context config fields.
- `C20_PHY_CR0_RAWCMN_DIG_AON_*`: always-on SRAM power-gate, MPLLA/MPLLB tune banks and tune-done status, recalibration control, power-gate/supervisor override input/output, PMA recalibration-bank selection, calibration status, RTUNE RX/TXDN/TXAVG values for indices 0-7, SRAM boot/load/init fields, firmware/raw version fields, APB timeout config, AON supervisor status/control, metadata and SRAM recovery-address fields.
- `C20_PHY_CR0_LANE0_DIG_ASIC_*`: starts lane 0 ASIC lane override fields and begins the TX override input register for lane 0.

Common layouts in this chunk are 16-bit PHY control registers with low-bit value fields, adjacent override-enable bits, and high `RESERVED_*` masks. Full-register value fields use `0xFFFFL`; many status/value fields use compact 6-bit, 8-bit, 10-bit, 12-bit, or 15-bit masks depending on the hardware field.

## Control Flow

There is no software control flow in this chunk. The ordering is generated register order: a `//REGISTER` comment, then shift macros for fields, then mask macros for the same fields.

The implied external use is:

1. Driver code selects the matching DCN 3.2.0 register offset from the companion offset/address header.
2. AMDGPU/DC register helpers combine that address with these shift/mask macros to read, write, or update a field.
3. Hardware programming sequences outside this file use these constants while controlling PHY PLLs, supervisor overrides, RTUNE calibration, analog transfer state, firmware/AON SRAM state, APB timeout behavior, and lane-level TX/RX controls.

PLL and calibration names imply sequencing dependencies such as programming override values before enabling override bits, requesting recalibration before polling done/status bits, and powering clocks/firmware/SRAM before reading dependent status. The actual sequencing rules are not encoded here.

## State And Side Effects

The macros themselves create no runtime state and have no side effects beyond defining preprocessor symbols.

When consumed by register access code, the constants describe mutable hardware state:

- MPLLA/MPLLB state: enable/divider/multiplier override values, bandwidth thresholds, VCO control, spread-spectrum fractional fields, calibration requests/results, tune banks, power FSM controls, power-up timing, and analog DAC/status outputs.
- Supervisor/common PHY state: reset and RTUNE handshake bits, reference/test clock controls, termination offsets, ASIC input/output mirrors, level override controls, and power/reset timing.
- Analog transfer state: analog status input/output, override outputs for bandgap/reference/supervisor/MPLL/PMIX/RTUNE paths, VREF controls, and CREG register-window fields.
- Raw common and AON state: common clock/control bits, firmware power-up and configuration status, context restore selection/configuration, ATE ALU registers, CTLE offset config, CREG access control, SRAM power/boot/load/init controls, firmware/raw version fields, APB timeout configuration, and always-on supervisor power/clock status.
- Lane 0 state: lane loopback/mode override and the beginning of TX override controls for clock-ready, reset, inversion, data enable, request, and low-power detect.

Some fields are likely read-only status mirrors or hardware acknowledgements, while others are write controls or override enables. This header does not identify access permissions, write-one-to-clear semantics, polling requirements, reset values, or legal enum values.

## Dependencies

This `_sh_mask` header must be paired with generated DCN 3.2.0 register offset/address definitions, especially:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`

Runtime users depend on AMDGPU display register helper macros/functions that know how to combine register offsets, masks, and shifts. The semantic source of truth is the DCN 3.2.0/C20 PHY hardware register database or specification; this chunk only exposes bit positions and masks.

Neighboring chunks are required to understand complete logical register blocks because the requested line range does not align to register boundaries.

## Risks And Invariants

- The chunk begins after the `//C20_PHY_CR0_SUP_DIG_MPLLA_BW_LOW_OVRD_IN` comment, so a naive comment-based inventory would miss the first visible register name unless previous-line context is considered.
- The chunk ends in the middle of `C20_PHY_CR0_LANE0_DIG_ASIC_TX_OVRD_IN_0`, before the remaining shifts and all masks for that register. The visible lane 0 TX override analysis is therefore incomplete.
- These macros are precision-sensitive generated data. A wrong suffix, instance number, field name, shift, or mask can compile cleanly while targeting the wrong hardware bits.
- The register families are highly repetitive across MPLLA/MPLLB, override/ASIC/status views, RTUNE value indices, tune banks, and context config registers. Repetition is intentional and should not be collapsed without checking hardware-instance identity.
- `RESERVED_*` masks are present throughout. Consumers should preserve reserved bits during read-modify-write unless a hardware spec explicitly permits writing them.
- Status-looking fields such as `*_DONE`, `*_ACK`, `*_STATUS`, `*_STAT`, `*_OUT`, and `*_PWR_STATE` should not be assumed writable merely because masks exist.
- Override fields usually appear as value plus enable pairs. Programming a value without its corresponding override-enable bit, or leaving an override-enable bit set unintentionally, can alter PLL, calibration, termination, or lane behavior.
- Calibration, PLL power, SRAM boot/load, firmware stop/ack, APB timeout, and lane TX reset/request fields likely have ordering and timing constraints outside this header.

## Unresolved Cross-Chunk References

- The previous chunk contains the comment for `C20_PHY_CR0_SUP_DIG_MPLLA_BW_LOW_OVRD_IN` and the immediately preceding `C20_PHY_CR0_SUP_DIG_MPLLA_OVRD_IN_1` fields that establish the start of the MPLLA override sequence.
- The next chunk contains the rest of `C20_PHY_CR0_LANE0_DIG_ASIC_TX_OVRD_IN_0`, including remaining shift fields and masks, plus subsequent lane 0 TX/RX register definitions.
- The companion `dcn_3_2_0_offset.h` file is needed to map these field masks to concrete register addresses.
- Driver source outside this header is needed to identify which of these PHY fields are actively programmed on DCN 3.2.0, which are read-only status, and which require polling, acknowledgement, or ordered delays.
- Hardware documentation or the original register database is required to verify reset values, legal enum encodings, access type, and safe programming order for C20 PHY PLL, RTUNE, analog transfer, SRAM/firmware, APB, and lane override fields.
