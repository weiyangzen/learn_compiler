## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

Partial generated AMD DCN 3.2 register bitfield header. This chunk defines `__SHIFT` and `_MASK` macros for Display Core Next DIO blocks, especially DisplayPort AUX channels, DDC/I2C control, and miscellaneous DIO power/clock/reset registers. It contains no executable logic, only C preprocessor constants used by driver code to compose, extract, or update hardware register fields.

Important visible symbol groups:

- `DP_AUX0_*` through `DP_AUX4_*`: repeated register-field definitions for five DP AUX instances. Covered registers include `AUX_CONTROL`, `AUX_SW_CONTROL`, `AUX_ARB_CONTROL`, interrupt/status registers, software/link-service data windows, DPHY TX/RX controls and status, GTC sync control/status/error registers, and AUX PHY wake control.
- `DC_I2C_*`: shared DDC/I2C engine fields for starting/resetting transactions, arbitration with SW/DMCU users, interrupt control, SW and DDC hardware status, DDC1-DDC5 speed/setup, transaction descriptors `TRANSACTION0..3`, indexed data access, EDID detection, and read-request interrupts.
- `DIO_*` / `DIG_*`: scratch registers, DP ALPM wake interrupt status, memory power status/control, DIO clock gating controls, power-management reset/busy flags, and per-DIG frontend/backend soft reset bits.

Dependencies are implicit: these macros are consumed by AMDGPU DC register access helpers elsewhere, likely alongside matching address-definition headers and register read/write macros. The naming convention encodes register, field, and operation: `REGISTER__FIELD__SHIFT` gives bit position, while `REGISTER__FIELD_MASK` gives the pre-shifted field mask. No types, functions, includes, or structs are visible in this chunk.

Integration role: this header is part of the hardware ABI boundary between the DRM AMD display driver and DCN 3.2 registers. Driver code can use these constants to program AUX/I2C/DDC transactions for monitor communication, EDID reads, DP AUX link-side reads, interrupt acknowledgement/masking, clock gating, power state, and soft reset sequencing.

Risks and caveats:

- Values must exactly match the ASIC register specification; a wrong mask or shift can corrupt adjacent hardware fields.
- Repeated AUX blocks are mechanically similar, so copy-generation errors are easy to miss.
- Some names intentionally alias the same bit, such as `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`, which both use shift `0x10` and mask `0x00010000L`.
- Fields named `*_MASK_MASK`, for example interrupt mask fields, are awkward but appear convention-derived and should not be “cleaned up” casually.
- The chunk begins mid-file and ends mid-definition, so include guards, surrounding register groups, and full `DIO_CLK_CNTL3` coverage are not visible.

Study notes: treat this as generated register metadata, not hand-authored behavior. When tracing runtime behavior, search for macro users rather than reading this file linearly. For AUX/I2C debugging, the status masks are especially relevant: timeout, overflow, HPD disconnect, invalid start/stop/sync, NACK, reply byte count, and arbitration status fields describe many failure modes surfaced by hardware.
