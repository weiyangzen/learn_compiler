# Chunk Research: chunk_5a92d16f4466_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 34621-36994

## Scope

This chunk is a generated DCN 3.1.4 shift/mask header slice. It is data-only C preprocessor content: no functions, structs, enums, inline helpers, or executable statements are defined here.

The range starts mid-register at the remaining `DC_PERFMON15_PERFMON_CNTL2` fields, continues through the rest of the `DC_PERFMON15` visible counter-value registers, then covers DIO I2C, DIO miscellaneous control/status, HPD0-HPD4 hot-plug-detect blocks, `DC_PERFMON16`, and most of the DP AUX0-AUX3 bitfield definitions. The range ends mid-register inside `DP_AUX3_AUX_DPHY_TX_CONTROL`; several masks for that same register are immediately outside this chunk.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This range contains 2,374 `#define` lines: 1,091 visible `__SHIFT` macros, 1,088 visible `_MASK` macros, and a small number of alias or continuation definitions that do not fit those suffix counts.
- These constants describe bit positions and masks for 32-bit MMIO registers. They are normally paired with register offsets from `dcn_3_1_4_offset.h`.
- Address blocks visible in this slice are:
  - `dce_dc_dio_dout_i2c_dispdec`
  - `dce_dc_dio_dio_misc_dispdec`
  - `dce_dc_dio_hpd0_dispdec` through `dce_dc_dio_hpd4_dispdec`
  - `dce_dc_dio_dio_dcperfmon_dc_perfmon_dispdec`
  - `dce_dc_dio_dp_aux0_dispdec` through the start of `dce_dc_dio_dp_aux3_dispdec`

Major register families covered:

- `DC_PERFMON15` tail fields: `PERFMON_CNTL2`, counter-value interrupt/status/ack fields, counter low/high readback fields, and low/high value registers.
- DIO I2C engine fields: global I2C control, arbitration, interrupt control, software status, DDC1-DDC5 hardware status, speed/setup registers, four transaction descriptors, data FIFO/index fields, EDID detect control, and read-request interrupts.
- DIO miscellaneous fields: scratch registers, DP ALPM wake interrupts, DIO memory power status/control, DIO clock controls, power-management controls, digital soft reset bits, HDMI RX status timer controls, generic interrupt message/clear bits, and per-link A-F control bits.
- HPD0-HPD4 fields: interrupt status/control, HPD sense and delayed sense, RX interrupt status, polarity, mask, ack, enable, fast train control, and toggle filter timing.
- `DC_PERFMON16`: full perf-counter control, control2, state, perfmon control/control2, counter-value interrupt/status/ack fields, and value readback fields.
- DP AUX0-AUX2: complete visible AUX control, software control, arbitration, interrupt control, software status, link-service status, data ports, DPHY TX/RX controls and status, GTC sync controls/status/error reporting, and PHY wake controls.
- DP AUX3: AUX control through LS data, DPHY TX reference control, and the first part of DPHY TX control.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow indirectly through compile-time register table construction and MMIO access helpers.

Typical consumer flow:

1. DCN314 source includes `dcn_3_1_4_offset.h` and `dcn_3_1_4_sh_mask.h`.
2. Register-list and field-list macros paste register and field tokens into names such as `DP_AUX0_AUX_CONTROL__AUX_RESET_MASK`.
3. Driver structures store the resulting offsets, masks, and shifts.
4. Runtime helpers such as `REG_UPDATE`, `REG_GET`, and component-specific AUX/I2C/IRQ helpers use those constants to read, write, or update MMIO register fields.

For this chunk, the main runtime paths affected by consumers are I2C/DDC transactions, AUX transactions, HPD IRQ handling, DIO clock/reset/power programming, link control, and performance counter setup/readback.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants are compile-time data used to isolate fields in hardware registers.
- Consumer-visible state includes:
  - I2C controller state: transaction count, DDC select, software/hardware transfer completion, NACK/timeout/overflow status, and read-request interrupts.
  - HPD state: current sense, delayed sense, RX interrupt status, IRQ masks/acks, polarity, connection/disconnection filter timers, and fast-training status.
  - DIO state: scratch registers, clock gating/control, memory power gating, ALPM wake events, digital soft resets, generic interrupt clear/message fields, and per-link enable/status fields.
  - AUX state: AUX enable/reset, arbitration ownership between software and DMCU, software and link-service transaction status, AUX data indices, DPHY timing/status, GTC synchronization status/error reporting, and PHY wake timing.
  - Perfmon state: counter event selection, run/stop gating, interrupt enable/status/ack, counter-state selection, and counter readback.

Because these are bit masks and shifts, a single incorrect value can preserve compilation while causing later MMIO writes to modify the wrong bitfield.

## Dependencies

- The matching register-offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`; for example it defines offsets such as `regDC_I2C_CONTROL`, `regHPD0_DC_HPD_INT_STATUS`, `regDC_PERFMON16_PERFCOUNTER_CNTL`, and `regDP_AUX0_AUX_CONTROL`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c` include this header.
- I2C consumers use field-list macros in `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.h` and operations in `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.c`.
- AUX consumers use macros in `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_aux.h`, including token-pasted field definitions for `DP_AUX0_AUX_*` registers. DCN314 resource setup also uses `DP_AUX0_AUX_CONTROL__AUX_RESET_MASK` for AUX engine reset masks.
- HPD and IRQ consumers include generic IRQ code and DCN314 IRQ service tables, which depend on exact HPD field naming and mask values.
- The generated macro names are cross-ASIC patterns. Similar names appear in other DCN/DCE shift-mask headers, but DCN 3.1.4 remains its own hardware contract.

## Risks And Invariants

- The key invariant is generated hardware-register fidelity. Numeric masks and shifts must match the DCN 3.1.4 register specification exactly.
- Register and field names are part of the API. Token-pasting macros require exact spelling, instance numbers, double-underscore separators, and suffixes.
- The chunk starts mid-register. `DC_PERFMON15_PERFMON_CNTL2__PERFMON_CNTOFF_INT_TYPE__SHIFT` is defined before this range, while the remaining shifts and all masks for that register are in this chunk.
- The chunk ends mid-register. `DP_AUX3_AUX_DPHY_TX_CONTROL` has all five visible shifts and only `AUX_TX_PRECHARGE_LEN_MASK` inside this range; the remaining masks are on lines 36995-36998.
- AUX arbitration fields intentionally include alias-style definitions: `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ` share the same shift/mask, and the DMCU equivalents also share the same shift/mask. Duplicate-value checks must account for these aliases.
- Repeated DP AUX0-AUX3 blocks must remain instance-consistent. Copying an AUX0 macro into AUX1/AUX2/AUX3 or vice versa may compile but route operations to the wrong AUX engine.
- Repeated HPD0-HPD4 blocks must preserve instance-specific prefixes. Interrupt routing and hot-plug detection depend on matching the correct HPD instance.
- Some fields expose status and ack bits in the same register group. Consumers often use write-one-to-ack behavior for interrupt/status registers; wrong masks can lose or spuriously clear hardware events.
- `SPARE_*` fields are still part of the generated ABI. Removing them may break table generation or future consumers even if current runtime code does not use them.

## Unresolved Cross-Chunk References

- Lines before 34621 contain the start of `DC_PERFMON15_PERFMON_CNTL2`; this chunk cannot independently verify that full register's shift/mask pairing.
- Lines after 36994 contain the remaining `DP_AUX3_AUX_DPHY_TX_CONTROL` masks, `DP_AUX3_AUX_DPHY_RX_CONTROL*`, TX/RX status, GTC sync, PHY wake, later AUX blocks if present, and the rest of the file.
- Register offsets and base indexes are outside this file slice and must be resolved through `dcn_3_1_4_offset.h`.
- The actual runtime sequencing for I2C, AUX, HPD, DIO reset/power, and perfmon programming is outside this generated header.
- The hardware register generator or source database is not visible here, so the authoritative reason for field widths, reserved gaps, alias fields, and block repetition remains external.
