## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5.1 register bitfield header. It defines C preprocessor constants for register field shifts and masks, not executable logic. The visible content maps display controller hardware register fields to bit positions for OTG timing generators, global sync/lock control, CRC capture, static screen detection, GSL sync, ODM memory power, performance counters, and DC I2C/DDC transactions.

Important symbol groups:

- `OTG1_*`, `OTG2_*`, `OTG3_*`: per-output timing generator field definitions. OTG1 appears only at the tail of its block, while OTG2 and OTG3 are more complete in this chunk.
- Timing fields include `OTG_H_TOTAL`, `OTG_H_BLANK_START_END`, `OTG_H_SYNC_A`, `OTG_V_TOTAL`, `OTG_V_BLANK_START_END`, `OTG_V_SYNC_A`, and related polarity/mode controls.
- Dynamic refresh / timing update fields include `OTG_V_TOTAL_MIN/MAX/MID`, `OTG_V_TOTAL_CONTROL`, `OTG_DRR_TIMING_INT_STATUS`, `OTG_DRR_V_TOTAL_REACH_RANGE`, `OTG_DRR_CONTROL`, and `OTG_DOUBLE_BUFFER_CONTROL`.
- Synchronization and update-lock fields include `OTG_GLOBAL_SYNC_STATUS`, `OTG_MASTER_UPDATE_LOCK`, `OTG_GSL_CONTROL`, `OTG_GSL_WINDOW_X/Y`, `OTG_VUPDATE_KEEPOUT`, and `OTG_GLOBAL_CONTROL0..4`.
- CRC/readback fields include `OTG_CRC_CNTL`, `OTG_CRC{0,1}_WINDOW*`, `OTG_CRC{0..3}_DATA_*`, and signature mask registers.
- Interrupt/status fields include vertical interrupt controls, trigger controls, snapshot status/control, force-count/force-vsync controls, and general OTG status/count registers.
- `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL*`, and `ODM_MEM_PWR_STATUS` cover shared display synchronization, OPTC clock gating/test clock selection, and ODM memory power state control.
- `DC_PERFMON15_*` defines performance counter configuration, state, interrupt/ack bits, and counter value readout masks.
- `DC_I2C_*` defines display I2C/DDC controller control, arbitration, interrupt, status, per-DDC speed/setup, transactions, data FIFO/indexing, EDID detect, and read-request interrupt fields.

Dependencies are implicit preprocessor consumers: these macros are meant to be included by AMD DRM/DC register access code that composes register values using `FIELD << SHIFT` and `MASK` constants. The file has no includes, functions, structs, or runtime dependencies visible in this chunk.

Integration role is hardware ABI support. The exact numeric masks and shifts are the contract between driver code and DCN 3.5.1 display hardware registers. Per-instance naming (`OTG2_...`, `OTG3_...`) allows common code or register tables to address repeated timing-generator blocks while preserving register-specific bit layouts.

Risks and caveats:

- This is partial: the chunk begins mid-definition (`ASK__OTG_CRC_SIG_BLUE_MASK__SHIFT`) and ends mid-`DC_I2C_READ_REQUEST_INTERRUPT` block, so file guards, earlier OTG0/OTG1 content, and later fields are not visible.
- Any incorrect mask or shift can cause silent hardware misprogramming, especially for interrupt ack/clear bits, clock/reset bits, power controls, and update-lock timing.
- Many masks use high bits such as `0x80000000L`; consumers must use appropriate unsigned-width handling to avoid signed-extension surprises in expressions.
- Repeated OTG2/OTG3 blocks appear structurally identical; copy-generation errors would be hard to spot manually and should be validated against the source register spec.
- Interrupt fields distinguish status, clear/ack, mask, and type bits. Confusing these can leave interrupts stuck, masked, or spuriously acknowledged.

Study notes: read this header as data, not logic. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, with masks already positioned in the 32-bit register. For driver behavior, the interesting follow-up is where these constants are referenced by AMD DC register read/write helpers, especially for OTG timing programming, VRR/DRR, CRC debug paths, DDC/I2C transactions, and performance monitoring.
