# Chunk Research: chunk_37d13be18335_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 34950-37364

## Scope

This chunk is part of a generated AMD DCN 2.0 register shift/mask header. It contains no functions, structs, runtime branches, or storage definitions. The exported API surface is preprocessor constants that encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for memory-mapped display registers. In this line range there are 2167 `#define` entries: 1091 shift constants and 1076 mask constants.

The chunk starts mid-register-family in the OPTC timing generator 5 (`OTG5`) block and ends in the middle of the `DP_AUX0_AUX_SW_STATUS` field list. It also crosses multiple address block comments that partition generated register definitions by hardware block.

## API Surface

The visible API consists of macros named in the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are consumed indirectly by AMD display register helper macros such as `REG_SET`, `REG_SET_N`, `REG_GET`, `REG_UPDATE`, `FN(reg, field)`, and `FD(reg__field)`. The corresponding register address macros are expected to live in `dcn_2_0_0_offset.h`, using matching register names such as `mmOTG5_OTG_V_TOTAL_CONTROL`.

Major exported register groups visible in this chunk:

- `OTG5_*`: timing generator 5 vertical timing, triggers, blanking, interlace, stereo, snapshots, interrupts, double-buffering, CRC, static-screen detection, global sync lock, vupdate keepout, DRR, DSC start position, pipe update status, and spare register fields.
- `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_*`, `OPTC_MISC_SPARE_REGISTER`: OPTC miscellaneous source selection, clock, output data merger memory power, and spare fields.
- `DC_PERFMON19_*`: OPTC-side display controller performance monitor 19 counter control, counter-state selection, report/count-off control, interrupt status/ack bits, and counter value readout fields.
- `DC_I2C_*`: DIO I2C software and hardware DDC control, arbitration, interrupt control, status, per-DDC speed/setup, transaction descriptors, data, EDID detection, and DDC read-request interrupt fields.
- `DIO_*`, `DCE_VCE_CONTROL`, `DIG_SOFT_RESET`: DIO scratch registers, memory power status/control, clock control, power management, digital soft reset controls, HDMI RX status timer, PSP/generic interrupt status/clear/message fields.
- `HPD0_*` through `HPD5_*`: hot-plug-detect interrupt status/control, HPD control, fast-train control, and toggle filter control fields for six HPD instances.
- `DC_PERFMON20_*`: DIO-side display controller performance monitor 20 definitions parallel to `DC_PERFMON19_*`.
- `DP_AUX0_AUX_*`: beginning of DisplayPort AUX channel 0 control, software control, arbitration, interrupt control, and the start of software status fields.

## Control Flow

There is no executable control flow in this chunk. Operational sequencing is implied by register semantics:

- Timing generator control flows are represented by fields for enabling/disabling `OTG5`, forcing count snapshots, selecting trigger sources, handling vertical total changes, double-buffering updates, locking master update state, and reporting pipe update status.
- Interrupt-like flows use repeated `*_INT`, `*_ACK`, `*_MASK`, `*_STATUS`, and `*_CLEAR` field triplets/quartets. These appear in vertical total, vertical interrupts, range timing, I2C, HPD, perfmon, PSP, and AUX blocks.
- I2C and AUX flows expose software-start/status fields (`AUX_SW_GO`, `AUX_SW_DONE`, `DC_I2C_SW_STATUS`), arbitration fields, timeout/error status bits, and read/write byte count fields. Driver code must combine these fields with polling or interrupt handlers in other files.
- Power-management flows are declarative: `ODM_MEM_PWR_*` and `DIO_MEM_PWR_*` fields expose control/status bits for memory power gating and light/deep sleep state, but this header does not sequence those transitions.

## State

The state represented here is hardware register state, not C object state. State categories include:

- Display timing and frame state: vertical totals, blank/sync windows, current line/frame counters, nominal vertical position, stereo field/eye state, global sync lock state, and pipe update state.
- Control latches and one-shot actions: trigger clear/manual trigger bits, force-count-now, count reset, master update lock, snapshot lock, interrupt ACK bits, HPD clear/ack bits, soft reset fields, and AUX/I2C transaction start fields.
- Readback/status fields: OTG pixel readback, CRC data, interrupt status, memory power status, clock status, I2C/AUX receive errors, HPD level/rx status, and perfmon counter values.
- Configuration fields: source selectors, polarity selectors, clock gates, timeout enables, DDC speed/setup timings, transaction byte counts, masks, CRC window bounds, static-screen thresholds, and filter timers.

Several fields intentionally alias one bit position/mask under two names. For example, `DP_AUX0_AUX_ARB_CONTROL__AUX_SW_USE_AUX_REG_REQ` and `DP_AUX0_AUX_ARB_CONTROL__AUX_SW_PENDING_USE_AUX_REG_REQ` share the same shift/mask, as do the DMCU AUX request aliases. Consumers must know whether the shared bit is interpreted as a request or pending status in the current access direction.

## Dependencies

Direct dependencies are preprocessor-only:

- Requires inclusion in a C compilation unit or another header that uses these macros.
- Depends on matching register offset/base-index definitions from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`.
- Depends on AMD display register access helpers that construct field descriptors from `REGISTER__FIELD` names and apply the associated shift/mask values.
- Depends on hardware documentation or generated register database correctness; the header itself has no validation logic.

Visible external semantic dependencies:

- Interrupt source mappings for I2C/DDC/HPD paths are defined outside this file, for example under `include/ivsrcid/dcn/`.
- Register helper macros in the display stack assume the `__SHIFT` and `_MASK` constants are paired and named exactly according to generated conventions.
- `DC_PERFMON19` and `DC_PERFMON20` fields depend on perfmon control code elsewhere to select counters, start/stop collection, acknowledge count-off interrupts, and read high/low counter values consistently.

## Risks

- Because this is generated bitfield data, a single incorrect mask or shift silently corrupts MMIO operations at runtime. Failures can appear as display timing instability, broken HPD/I2C/AUX communication, failed link training, lost interrupts, power-gating problems, or invalid performance counter reads.
- Several status/control fields are write-one-to-clear or ACK-style by naming convention. Incorrect use of `_ACK`, `_CLEAR`, or `_MASK` fields can lose interrupts or leave interrupt lines asserted.
- The chunk starts and ends mid-logical block: preceding `OTG5` horizontal/vertical definitions are outside this chunk, and following `DP_AUX0` status/transaction definitions continue after the chunk. Any per-file synthesis must merge adjacent chunks to avoid incomplete block descriptions.
- Repeated HPD0-HPD5 and DDC1-DDC6 patterns create copy/paste risk in consumers. Instance-specific register addresses and masks must remain aligned by suffix.
- Aliased field names with identical masks can be semantically directional. Treating a pending/status alias as a write request alias, or the reverse, can be wrong even when the bit position is identical.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on callers handling unsigned register values correctly.

## Unresolved Cross-Chunk References

- The `OTG5` block began before line 34950. Horizontal timing, earlier vertical total fields, and the address-block marker for the OPTC timing generator are outside this chunk.
- The `DP_AUX0_AUX_SW_STATUS` register is incomplete at line 37364. Additional SW status masks and likely later AUX LS/status/data/timing registers must be read from the following chunk.
- File-level purpose and include relationships require earlier/later chunks: this slice does not include the header guard close context except by whole-file inspection, and it does not include all generated register families.
- Consumer code that maps these generated fields into register lists is outside this source file. The final merged report should connect this header to the DCN 2.0 resource, timing generator, AUX, I2C, HPD, perfmon, and DMUB/DC register access code that includes it.
