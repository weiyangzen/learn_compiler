# Chunk Research: chunk_ccf93675cc6f_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 37365-39705

## Scope

This chunk is a generated-style register shift/mask slice for AMD DCN 3.2.1 display I/O hardware. It contains only `#define` constants for bit shifts and masks; there are no functions, structs, enums, storage objects, preprocessor conditionals, or executable statements in the requested range.

The range begins in the middle of the `DP_AUX0_AUX_ARB_CONTROL` field list, then covers the rest of the `DP_AUX0` AUX/DDC support fields, complete `DP_AUX1` through `DP_AUX4` AUX field blocks, the shared display I2C controller field block, and most of the DIO miscellaneous control block. It ends in the middle of `DIO_LINKB_CNTL`.

## APIs And Data Defined

The API exported by this header slice is a macro namespace consumed by AMD display register helper tables:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field bit mask.
- Field names are global C preprocessor symbols after inclusion and must match the offset macros in the companion DCN 3.2.1 offset header.

Major register families in this chunk:

- Partial `DP_AUX0`: tail of `AUX_ARB_CONTROL`, then interrupt control, software and link-service status, software and link-service data buffer access, AUX DPHY TX/RX timing/status, GTC sync control/error/controller/status fields, and AUX PHY wake fields.
- Complete `DP_AUX1`, `DP_AUX2`, `DP_AUX3`, and `DP_AUX4` address blocks: each instance repeats the same logical register set for AUX enable/reset, LS read/update, HPD selection, SW command launch, arbitration between SW and DMCU users, interrupt acknowledgment/masking, SW/LS transaction status, data indexing, DPHY timing/status, GTC sync, and PHY wake.
- `DC_I2C_*`: shared DIO I2C controller fields for controller start/reset/DDC selection/transaction count, arbitration with DMCU/HW users, SW and per-DDC interrupt status/ack/mask bits, SW status/error bits, DDC1-DDC5 HW status, DDC1-DDC5 speed/setup timing, four transaction descriptors, circular data buffer access, EDID detect control, and DDC read-request interrupts for DDC1-DDC6/VGA.
- `DIO_*` miscellaneous fields: scratch registers, DP ALPM wakeup status per DIG A-G, DIO memory power status/control for I2C and DP links A-G, DIO clock gate disables, DIO power management reset/busy flags, per-DIG front/back-end soft resets, SOCCLK/SYMCLK/AFMT/TMDS clock gating, HDMI RX status timer fields, and the start of DIO link encoder selection.

The repeated AUX instances expose nearly identical bit layouts. This lets higher-level code use instance tables while reusing generic field names or generated per-instance field maps.

## Control Flow

There is no runtime control flow in this header chunk. The only ordering is generated register-map ordering:

1. Finish the already-open `DP_AUX0` block.
2. Define complete `DP_AUX1` through `DP_AUX4` blocks.
3. Define the shared DIO I2C controller fields.
4. Define DIO miscellaneous fields through the beginning of link-control selection.

Runtime sequencing is in consumers. For example, I2C code uses these fields to acquire the engine, deassert soft reset, program speed/setup, select a DDC line, write transaction descriptors and data bytes, set `DC_I2C_GO`, poll/interpret status, and release arbitration.

## State And Data Effects

This chunk has no direct state effects. It does not read or write registers by itself.

The constants indirectly describe hardware state touched by consumers:

- AUX state: enable/reset, HPD/disconnect behavior, SW and link-service transaction progress, receive errors, DPHY timing, GTC sync lock/error state, and PHY wake handshakes.
- I2C state: engine ownership, queued transfer behavior, reset/start flags, active DDC line, transfer count, NACK/timeout/abort/done status, HW EDID detect status, transfer timing, and circular buffer index/data access.
- DIO state: low-power memory gating for I2C and DP links, clock gate disables, soft reset bits for DIG front/back ends, ALPM wake status, HDMI RX timer status, and link-to-HPO encoder selection.

Incorrect field values here can cause correct-looking register helper calls to write the wrong bit within the correct register.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h` supplies the matching MMIO register offset macros. This file supplies bit positions and masks only.
- AMD display register helper macros such as `REG_GET`, `REG_UPDATE`, `REG_SET`, and generated field-table macros depend on the `REGISTER__FIELD__SHIFT/MASK` naming convention.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.h` maps many `DC_I2C_*`, `DIO_MEM_PWR_CTRL`, and `DIO_MEM_PWR_STATUS` fields into `dce_i2c_shift` and `dce_i2c_mask`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.c` uses those I2C fields for engine setup, transfer execution, status interpretation, data buffer reads/writes, speed programming, arbitration, and low-power memory handling.
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/hw_ddc.c` and `display/dc/gpio/ddc_regs.h` use DDC setup fields for EDID detect enable/mode handling.
- DIO memory power fields are referenced by display HW sequencing and I2C code to manage I2C/DP block light-sleep behavior.
- AUX field consumers are expected in DisplayPort AUX/DDC/link code; this chunk alone does not show those call sites.

## Risks And Invariants

- Boundary risk: line 37365 starts inside `DP_AUX0_AUX_ARB_CONTROL`; earlier shift definitions and the register comment are outside this chunk. A reader cannot reconstruct the full AUX0 arbitration field set from this chunk alone.
- Boundary risk: line 39705 ends after `DIO_LINKB_CNTL__HPO_HDMI_ENC_SEL__SHIFT`; the remaining `DIO_LINKB_CNTL` fields and masks are in the next chunk.
- The macro names encode instance number. Copying `DP_AUX3_*` masks into a `DP_AUX4` field table, or mixing DCN 3.2.1 shifts with another ASIC's offset header, would silently target the wrong instance or bit layout.
- Some fields have similar or aliased semantics, such as `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ` sharing the same bit position/mask, and likewise for DMCU AUX requests. Consumers must know whether they are writing a request bit or reading pending state.
- Status/ack/mask naming is repetitive across AUX, GTC sync, I2C done, and DDC read-request interrupt fields. Confusing an interrupt status bit with its ACK or mask bit can lose interrupts or leave them stuck.
- I2C transaction fields are split across four transaction registers, while generic code may use only the transaction0 field names in reusable tables. Field-list generation must preserve the intended aliasing or per-transaction mapping.
- DIO clock, reset, and memory-power fields are global or multi-link in effect. A bad mask can affect several display links, not just one connector.
- `0xFFFFFFFFL` scratch masks and high-bit masks rely on unsigned register helper behavior; signed interpretation in ad hoc code would be risky.

## Unresolved Cross-Chunk References

- The beginning of the `DP_AUX0` address block, including `DP_AUX0_AUX_CONTROL`, `DP_AUX0_AUX_SW_CONTROL`, and the first part of `DP_AUX0_AUX_ARB_CONTROL`, is before this chunk.
- The rest of `DIO_LINKB_CNTL`, plus likely `DIO_LINKC_CNTL` and later link-control blocks, follows this chunk.
- The companion offset definitions for every register in this slice are outside this file and must be checked in `dcn_3_2_1_offset.h`.
- File-level license, include guard, earlier DCCG/clock/register families, later DIO/audio/register families, and final `#endif` are outside the requested range.
- Hardware-level sequencing requirements, reset timing, polling timeouts, write-one-to-clear behavior, and reserved-bit constraints are not represented in this generated mask header and must be resolved from consumer code or hardware documentation.
