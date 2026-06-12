# Chunk Research: chunk_07467fe96450_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 37366-39705

## Scope

This chunk is part of AMD DCN 3.2.0's generated `*_sh_mask.h` register-field header. It contains preprocessor constants only: field shift macros named `REGISTER__FIELD__SHIFT` and bit mask macros named `REGISTER__FIELD_MASK`. There are no C functions, structs, runtime branches, or storage definitions in the chunk. The practical API surface is the set of symbolic register field names consumed by AMDGPU display code through register access helpers and register-list macros defined elsewhere.

The range begins in the middle of `DP_AUX0_AUX_CONTROL` masks and ends in the middle of `DIO_CLK_CNTL3` masks.

## APIs And Register Macro Surface

The chunk exposes DisplayPort AUX channel field definitions for AUX instances 0 through 4:

- `DP_AUX0_*`: tail of `AUX_CONTROL`, then `AUX_SW_CONTROL`, `AUX_ARB_CONTROL`, `AUX_INTERRUPT_CONTROL`, `AUX_SW_STATUS`, `AUX_LS_STATUS`, `AUX_SW_DATA`, `AUX_LS_DATA`, DPHY TX/RX control/status, GTC sync control/error/status, and `AUX_PHY_WAKE_CNTL`.
- `DP_AUX1_*` through `DP_AUX4_*`: complete repeated AUX register-field sets for address blocks `dcn_dc_dio_dp_aux1_dispdec` through `dcn_dc_dio_dp_aux4_dispdec`.

The AUX API surface includes:

- Basic control fields: `AUX_EN`, `AUX_RESET`, `AUX_RESET_DONE`, `AUX_LS_READ_EN`, `AUX_LS_UPDATE_DISABLE`, `AUX_IGNORE_HPD_DISCON`, `AUX_MODE_DET_EN`, `AUX_HPD_SEL`, `AUX_IMPCAL_REQ_EN`, `AUX_TEST_MODE`, `AUX_DEGLITCH_EN`, and spare bits.
- Software transaction fields: `AUX_SW_GO`, `AUX_LS_READ_TRIG`, `AUX_SW_START_DELAY`, `AUX_SW_WR_BYTES`, `AUX_SW_DATA_RW`, `AUX_SW_DATA`, `AUX_SW_INDEX`, and `AUX_SW_AUTOINCREMENT_DISABLE`.
- Arbitration fields: `AUX_ARB_PRIORITY`, `AUX_REG_RW_CNTL_STATUS`, `AUX_NO_QUEUED_SW_GO`, `AUX_NO_QUEUED_LS_GO`, SW/DMCU use-request bits, pending aliases, and done-using bits.
- Interrupt fields: SW done, LS done, GTC sync lock done, and GTC sync error interrupt/ack/mask triplets.
- Status fields: done/request, timeout state, timeout, overflow, HPD disconnect, partial byte, non-AUX mode, minimum-count violation, invalid stop/start/sync/receive states, reply byte count, AUX arbitration status, LS CP IRQ, LS updated/ack, GTC sync NACK/master request, and GTC sync controller lock/error state.
- Physical-layer fields: TX reference select/rate/divider, TX precharge and output-enable timing, RX start/receive windows, threshold/phase detection controls, RX timeout/precharge skip, and TX/RX half-symbol period/status fields.
- GTC sync fields: enable, impedance calibration, calibration interval, lock acquisition/maintenance periods, block request, interval reset window, retry/attempt counts, potential/definite error thresholds, lock acquisition timeout, phase-adjust violation, critical/max-error flags, and controller state.
- PHY wake fields: `DP_AUX_PHY_WAKE_GO`, `PENDING`, `PRIORITY`, and `ACK`.

The chunk then exposes the DIO I2C register field definitions for address block `dcn_dc_dio_dout_i2c_dispdec`:

- `DC_I2C_CONTROL`: software go, send-reset, transaction count, DDC select, start-line, and software status reset.
- `DC_I2C_ARBITRATION`: software priority, DDC hardware priority, arbitration done, software use/pending request aliases, software done-using, DMCU use/pending request aliases, and DMCU done-using.
- `DC_I2C_INTERRUPT_CONTROL`: software done interrupt/ack/mask plus DDC1-DDC6 and DDCVGA hardware-done interrupt/ack/mask fields.
- `DC_I2C_SW_STATUS`: software status, done, aborted, timeout, interrupted, buffer overflow, stopped-on-NACK, per-transaction NACK0-NACK3, and request state.
- `DC_I2C_DDC1_HW_STATUS` through `DC_I2C_DDC5_HW_STATUS`: hardware status/done/request/urgent and EDID detect status, valid-try count, and EDID detect state.
- `DC_I2C_DDC1_SPEED` through `DC_I2C_DDC5_SPEED`: threshold, filter disable during stall, start/stop timing control, and prescale.
- `DC_I2C_DDC1_SETUP` through `DC_I2C_DDC5_SETUP`: data/clock drive enables, data drive selection, reset length, EDID detect enable/mode, DDC enable, intra-byte delay, intra-transaction delay, and time limit.
- `DC_I2C_TRANSACTION0` through `DC_I2C_TRANSACTION3`: read/write, stop-on-NACK, start, stop, and byte count.
- `DC_I2C_DATA`: data read/write selector, data byte, data index, and index-write bit.
- `DC_I2C_EDID_DETECT_CTRL`: EDID detect wait time, number of tries until valid, and send-reset control.
- `DC_I2C_READ_REQUEST_INTERRUPT`: DDC1-DDC6 and DDCVGA read-request occurred/int/ack/mask fields plus common read-request ack-enable and interrupt type.

Finally, the chunk exposes DIO miscellaneous field definitions for address block `dcn_dc_dio_dio_misc_dispdec`:

- `DIO_SCRATCH0` through `DIO_SCRATCH7`: full 32-bit scratch masks.
- `DIO_DP_ALPM_WAKEUP_INTERRUPT_STATUS`: per-DIG A-G DP ALPM wakeup status bits.
- `DIO_MEM_PWR_STATUS`, `DIO_MEM_PWR_CTRL`, and `DIO_MEM_PWR_CTRL2`: I2C and DP A-G memory power state, light-sleep disable, and light-sleep force bits.
- `DIO_CLK_CNTL`: DIO/reference clock gate disables and per-DIG A-G display-clock gate disables.
- `DIO_POWER_MANAGEMENT_CNTL`: power-management reset and all-busy-off fields.
- `DIG_SOFT_RESET`: per-DIG A-G frontend/backend soft reset bits.
- `DIO_CLK_CNTL2`: DIO test-clock select plus SOCCLK, AFMT, and symbol-clock gate disables for links A-G.
- `DIO_CLK_CNTL3`: starts TMDS-related symbol-clock gate disable fields for links A-G, but the register's masks continue after the chunk boundary.

## Control Flow

There is no executable control flow in this range. Compile-time consumers use these macros as constants when composing register reads, writes, updates, interrupt masks, and field extraction expressions. The apparent hardware control flow encoded by the field names is:

- AUX transaction setup writes control/data fields, requests AUX ownership through arbitration fields, triggers `AUX_SW_GO` or LS read, polls or handles done/status/interrupt bits, and acknowledges status/interrupt fields.
- I2C transaction setup selects a DDC line, programs transaction descriptors and data FIFO/index fields, starts with `DC_I2C_GO`, then observes software or DDC hardware status/interrupt fields.
- DIO miscellaneous control gates clocks, forces or disables light sleep, asserts soft resets, and reports ALPM wake or memory-power state per display link.

The actual sequencing, locking, polling, and error handling live outside this header.

## State

The chunk defines state only as hardware register bit positions and masks. Important state classes include:

- AUX engine state: reset completion, software/LS/GTC request-done status, arbitration status, active TX/RX DPHY states, timeout states, reply byte counts, LS update/CP IRQ bits, GTC sync controller state, GTC lock/error flags, and PHY wake pending/ack state.
- AUX error state: RX timeout, overflow, HPD disconnect, partial byte, non-AUX mode, min-count violation, invalid stop/start/sync/receive bits, GTC sync NACK, lock loss/acquisition timeout, phase adjust violation, critical error, and max potential/definite error reached.
- I2C state: software status/done/request/error bits, per-transaction NACK bits, DDC hardware status/done/request/urgent fields, EDID detect status/count/state, read-request interrupt state, and interrupt mask/ack bits.
- DIO state: scratch registers, ALPM wakeup status per DIG, memory power state per I2C/DP block, light sleep force/disable controls, display/reference/SOCCLK/symbol-clock gate-disable bits, power-management reset/busy fields, and per-DIG soft-reset state.

## Dependencies

This header depends only on the C preprocessor and include guard from the surrounding file. The chunk's constants are meaningful only when paired with:

- Matching DCN 3.2.0 register address definitions, typically in the corresponding `dcn_3_2_0_offset.h` file.
- AMD display register access helper macros/functions that combine offsets, masks, and shifts for reads/writes.
- Hardware documentation or generated register databases that define field semantics beyond the symbolic names.
- Code including `dcn/dcn_3_2_0_sh_mask.h`, such as DCN 3.2 display, GPIO, IRQ, DMUB, clock/resource, and AMDGPU code in this tree.

The repeated `DP_AUXn_*` macro families depend on the naming convention that maps AUX instance number to a display AUX block. The DDC/I2C families similarly depend on DDC lane numbering and the DDCVGA special path used by external consumers.

## Risks

- The file is generated-style register data. Manual edits risk silent hardware misprogramming because a wrong mask or shift can compile cleanly but direct writes to the wrong field or fail to acknowledge status bits.
- The range starts after the initial `DP_AUX0_AUX_CONTROL` shift definitions and lower masks. Any standalone analysis of AUX0 control from this chunk alone is incomplete.
- The range ends before the final `DIO_CLK_CNTL3` masks and before subsequent DIO miscellaneous registers. Any generated parser or report merger must join the next chunk to get the complete register group.
- Several fields use alias names with identical shifts/masks, for example `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`, plus the equivalent DMCU aliases. Consumers must preserve aliases because read and write semantics may differ even when the physical bit is the same.
- Many interrupt registers use names ending in `_MASK_MASK` because the field itself is named `..._MASK`. String-based tools that split suffixes naively can misclassify these as duplicate or malformed mask definitions.
- The macro names are global preprocessor symbols. Collisions are avoided by generated prefixes; adding similar names manually would have translation-unit-wide effects.
- The constants use `L`-suffixed literals. Consumers should avoid assumptions about signedness beyond the existing AMD register-helper conventions, especially for high-bit masks such as `0x80000000L`.

## Unresolved Cross-Chunk References

- Lines before 37366 contain the missing start of `DP_AUX0_AUX_CONTROL`, including its comment, shift fields, and lower masks through `AUX_MODE_DET_EN_MASK`.
- Lines after 39705 contain the remaining `DIO_CLK_CNTL3` masks for `SYMCLKE_G_TMDS_GATE_DIS`, `SYMCLKF_G_TMDS_GATE_DIS`, and `SYMCLKG_G_TMDS_GATE_DIS`, then the next DIO register groups such as `DIO_HDMI_RXSTATUS_TIMER_CONTROL`.
- Actual register offsets for all macros in this chunk are outside this `*_sh_mask.h` range and must be resolved from the matching offset header or higher-level register tables.
- Runtime users of these fields are outside the chunk; this report infers intended usage from field names and AMD register-header conventions, not from local executable code.
