## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated-style hardware register bitfield header for AMD DCN 3.1.5 display hardware. It defines C preprocessor constants for register field shifts and masks, with naming shaped as:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`

The visible region covers display I/O blocks for VPG/DME metadata packet handling, DisplayPort AUX channels, DC I2C/DDC, and DIO scratch/power status registers.

Important visible register groups:

- `DME4_DME_CONTROL`, `DME4_DME_MEMORY_CONTROL`: metadata engine enable/status, DB pending/taken/clear/disable, missed transmission flags, and DME memory power state controls.
- `VPG4_*`: video packet generator generic packet access/data, frame/immediate update controls for generic packets 0-14, lock/conflict status, memory power, ISRC data, MPEG info fields.
- `DP_AUX0_*` through `DP_AUX4_*`: repeated DisplayPort AUX controller definitions for five AUX instances.
  - Control/reset/enable: `AUX_CONTROL`
  - Software transaction launch: `AUX_SW_CONTROL`
  - Arbitration between SW/DMCU: `AUX_ARB_CONTROL`
  - Interrupts: `AUX_INTERRUPT_CONTROL`
  - SW/link-service/GTC status: `AUX_SW_STATUS`, `AUX_LS_STATUS`, `AUX_GTC_SYNC_STATUS`
  - AUX data windows: `AUX_SW_DATA`, `AUX_LS_DATA`
  - DPHY timing/status: `AUX_DPHY_TX_*`, `AUX_DPHY_RX_*`
  - GTC sync controls/errors/status
  - PHY wake handshake: `AUX_PHY_WAKE_CNTL`
- `DC_I2C_*`: I2C controller configuration, arbitration, SW status, DDC hardware status for DDC1-DDC5, per-DDC speed/setup, transactions 0-3, data FIFO/indexing, EDID detect control, and read-request interrupts.
- `DIO_SCRATCH0` through `DIO_SCRATCH7`: full 32-bit scratch registers.
- `DIO_MEM_PWR_STATUS`: begins at the end of the chunk and is truncated after several memory power state fields.

Dependencies are implicit: this header provides constants consumed by AMDGPU/DC display code that performs register read/modify/write operations. It does not include functions, structs, includes, or compile-time logic in the visible chunk. The constants depend on the hardware register layout being correct for DCN 3.1.5.

Integration role: this file is ABI-adjacent hardware interface data. Driver code likely combines these masks/shifts with register address headers and accessor macros to program display engine blocks. The repeated `DP_AUXn_*` and `DC_I2C_DDCn_*` definitions allow common AUX/DDC logic to target specific physical instances by selecting the appropriate register set.

Risks:

- Any incorrect shift or mask can silently program the wrong hardware bit, causing display link bring-up, AUX/I2C, EDID, metadata packet, or power-management failures.
- Repeated blocks are highly mechanical; copy-generation errors between AUX instances or DDC instances would be hard to notice by review.
- Several fields intentionally alias the same bit, e.g. `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`; code must respect whether a bit is write/request versus read/status depending on register semantics.
- Names like `*_MASK_MASK` are awkward but systematic, representing fields whose hardware name ends in `_MASK`; consumers must use the exact generated names.
- The chunk starts and ends mid-file, so include guards, address definitions, and complete `DIO_MEM_PWR_STATUS` coverage are not visible here.

Study notes: treat this as a register contract rather than algorithmic code. When studying call sites, look for macros that take `*_MASK` and `*_SHIFT` pairs to pack/unpack fields. The major concepts in this chunk are DisplayPort AUX transaction control/status, DDC/I2C EDID access, VPG generic/metadata packet updates, and low-power state reporting.
