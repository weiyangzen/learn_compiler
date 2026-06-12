# Chunk Research: chunk_51f3048ce32c_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 8809-11027

## Scope

This chunk is a generated AMD DCN 3.5.1 shift/mask header segment. It contains C preprocessor field definitions only: each visible symbol maps a hardware register field to either a bit shift (`__SHIFT`) or a bit mask (`_MASK`). There are no functions, structs, statements, branches, or runtime control paths in this range.

The requested range starts in the middle of `DISP_INTERRUPT_STATUS_CONTINUE19`, at the mask half of Azalia endpoint audio interrupt fields, then covers display interrupt status continuation registers, interrupt destination routing fields, DMCUB/RBBMIF/register-window fields, writeback/MCIF/MMHUBBUB fields, DC performance monitor 3, Azalia stream/clock fields, and the beginning of DC performance monitor 4. It ends after two `DC_PERFMON4_PERFCOUNTER_CNTL2` shift defines, before the rest of that register's fields.

Within lines 8809-11027 there are 2219 `#define` entries over 253 register-name prefixes: 1104 shift defines and 1115 mask defines.

## APIs And Register Families

The public interface of this chunk is the macro set consumed by AMDGPU display register helpers. Main families visible in this range:

- `DISP_INTERRUPT_STATUS_CONTINUE19` through `DISP_INTERRUPT_STATUS_CONTINUE25`: bit positions and masks for chained display interrupt status registers. Covered events include Azalia endpoint audio format/enabled/disabled transitions, DIG G/H fast-training and stream-disable interrupts, OTG CPU static-screen, v-update, GSL vsync-gap, vstartup, vready, v-update-without-lock, DRR v-total-reach, DMCUB outbox, GFX trigger, and DMCUB undefined-address fault status.
- `DC_GPU_TIMER_START_POSITION_*`: compact 3-bit timer start-position selectors for vready, flip, v-update-without-lock, and flip-away events across display pipes.
- `*_INTERRUPT_DEST`: interrupt destination/routing fields for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP perf counters, MPC, OPP, OPTC, OTG0-OTG5, DIG, I2C/DDC/HPD, DIO, DCIO, HPD, AZ, AUX, DSC, and HPO. Most fields are small destination selectors or per-source routing bits.
- `DMCUB_RBBMIF_*` and `RBBMIF_*`: DMCUB RBBM interface security, timeout, status, interrupt status, timeout-disable, and status-flag fields.
- `DMCUB_REGION*` and `DMCUB_REGION3_CW*`: DMCUB memory region offset/top-address/base-address fields, including high-word fields and repeated code-window definitions for region 3.
- `DMCUB_INTERRUPT_ENABLE`, `DMCUB_INTERRUPT_ACK`, `DMCUB_INTERRUPT_STATUS`, and `DMCUB_INTERRUPT_TYPE`: DMCUB timer, inbox, outbox, GPINT0-GPINT6, GPINT_IH, and undefined-address fault enable/ack/status/type fields.
- Other `DMCUB_*`: external interrupt status/context/ack, instruction/data fault addresses, security control, memory control, inbox/outbox base/size/read/write pointers, timers, scratch registers, control/reset, GPINT data ports, low-speed wake, memory power, current timer, processor id, and undefined-address fault address.
- `MCIF_WB_*`: writeback buffer-manager control/status, per-buffer status/status2, pitch, buffer Y/C addresses and high addresses, arbitration, SCLK/self-refresh/clock-gater controls, security, luma/chroma size, resolution, VMID, min TTO, p-state latency watermark, and watermark fields.
- `MMHUBBUB_*`, `WBIF_*`, `DMU_IF_ERR_STATUS`, and `MULTI_LEVEL_QOS_CTRL`: warmup, memory power, clock, reset, client id, VMID, outstanding counters, and QoS/error-status field definitions around memory hub/writeback interfaces.
- `DC_PERFMON3_*`: performance counter 3 control, counted-value selection, counter state selection, perfmon run/count-off control, cvalue interrupt/ack/status, and high/low counter-value fields.
- `AZF0STREAM0` through `AZF0STREAM7` and `AZ_CLOCK_CNTL`: Azalia stream indexed register access/data fields and Azalia clock-gating/test-clock fields.
- `DC_PERFMON4_PERFCOUNTER_CNTL` and the start of `DC_PERFMON4_PERFCOUNTER_CNTL2`: performance counter 4 event selection, counted-value selection, increment mode, hardware control, run-enable mode, count-off behavior, restart, interrupt enable, active status, selector bits, and the first two CNTL2 shift fields.

## Control Flow

There is no direct control flow in this header chunk. Its effective behavior occurs through preprocessing and register-helper expansion:

- DCN 3.5.1 display code includes `dcn_3_5_1_offset.h` with this matching `dcn_3_5_1_sh_mask.h`.
- Register-list macros in display, DMUB, IRQ, and resource code concatenate logical register and field names into these generated symbols.
- Helper macros such as `REG_GET`, `REG_SET`, `REG_UPDATE`, `DMUB_SR`, `DMUB_SF`, and IRQ table constructors use the shift/mask values to extract or update fields inside MMIO register values.
- Runtime sequencing is controlled by the consumers, not by this file. For example, DMCUB interrupt paths use enable, status, and ack fields as separate register operations; this chunk only defines the bit layout those operations rely on.

## State And Data

The chunk encodes static hardware bitfield layout for DCN 3.5.1:

- Every field is represented as numeric preprocessor data, typically a shift and a mask. Single-bit fields use one-bit masks; multi-bit selectors use packed masks such as `0x00000F00L`, `0x0FFFFF00L`, or full-width `0xFFFFFFFFL`.
- Chained `DISP_INTERRUPT_STATUS_CONTINUE*` registers reserve bit 31 as the continuation bit to the next status register in several entries, visible as `DISP_INTERRUPT_STATUS_CONTINUE*_MASK` or `__SHIFT`.
- The interrupt destination families encode routing state for many display blocks. These fields are stateful in hardware, but this header stores only field locations.
- DMCUB region and code-window macros expose address-window configuration state, including low/high split offsets and top addresses.
- DMCUB inbox/outbox, scratch, timer, GPINT, interrupt, and fault-address fields describe the software-visible interface between host display code and the display microcontroller.
- MCIF writeback fields describe buffer-manager state: active/locked/overflow/disabled status, buffer tags, current/next buffer IDs, line counters, TMZ/security flags, Y/C addresses, pitches, dimensions, and watermark/QoS knobs.
- DC perfmon fields define programmable counter state, event selectors, interrupt status/ack bits, count-off modes, and counter readback fields.
- Azalia stream fields expose an indexed stream-register access pattern: each stream has an 8-bit register index, write-enable bit, and 32-bit data register.

## Dependencies

Visible and inferred dependencies include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`, which directly includes this DCN 3.5.1 shift/mask header for DMUB register access.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`, which directly includes this header and uses field masks in IRQ source tables, including DMCUB outbox interrupt enable/ack/status fields.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`, which directly includes this header with the matching offset header while building DCN 3.5.1 resources.
- The matching offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`, required to pair register offsets with the field shifts/masks defined here.
- DMUB register-list headers and code such as `dmub_dcn35.h` and `dmub_dcn35.c`, where `DMCUB_INTERRUPT_ENABLE` and fields like `DMCUB_GPINT_IH_INT_EN` are used through generated `DMUB_SR`, `DMUB_SF`, and `REG_UPDATE` helpers.
- IRQ source-id headers such as `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/dcn/irqsrcs_dcn_1_0.h`, which document many `DISP_INTERRUPT_STATUS_CONTINUE20/21/22/24` interrupt names and source IDs that correspond to fields in this chunk.
- Common AMD display register-access machinery under `sources/linux/drivers/gpu/drm/amd/display/dc/` and `sources/linux/drivers/gpu/drm/amd/display/dmub/`, which relies on exact macro spellings rather than ordinary C symbol lookup.

## Risks

- This is generated register metadata, so a wrong numeric shift or mask can silently direct driver code to the wrong bit while still compiling.
- The chunk starts and ends inside register definitions. A reader looking only at this range will see partial `DISP_INTERRUPT_STATUS_CONTINUE19` and partial `DC_PERFMON4_PERFCOUNTER_CNTL2` coverage.
- Shift/mask pairs must stay synchronized. A mask with the right name but wrong width or bit position can corrupt adjacent fields during `REG_UPDATE` operations.
- Repeated destination and per-instance families are copy/generator-drift sensitive: OTG0-OTG5, stream0-stream7, buffer1-buffer4, GPINT0-GPINT6, and DMCUB region/code-window repeats differ mainly by name and bit slot.
- Interrupt fields have hardware side effects in their consumers. Incorrect enable, ack, status, or type masks can lose interrupts, repeatedly fire an IRQ, or prevent DMCUB host communication.
- DMCUB memory-region and fault-address fields are security- and stability-sensitive. Wrong masks for region bounds, offsets, or security controls can break firmware memory isolation or fault diagnosis.
- Writeback/MCIF fields interact with buffer ownership, security/TMZ state, watermarks, and overflow handling. Bitfield errors can cause capture corruption, stale buffers, underruns/overruns, or security-state mismatch.
- Perfmon counter fields are dense selector/control surfaces. Wrong field placement can produce misleading telemetry without an obvious functional failure.

## Unresolved Cross-Chunk References

- `DISP_INTERRUPT_STATUS_CONTINUE19` begins before line 8809. Its shift definitions and earlier masks for endpoint format changes and endpoint0-3 audio-enabled interrupts are outside this chunk.
- `DC_PERFMON4_PERFCOUNTER_CNTL2` continues after line 11027. The remaining shift fields and all masks for that register are outside this chunk, followed by additional `DC_PERFMON4_*` definitions.
- File-level provenance, header guards, include context, and earlier DCN 3.5.1 register field families are outside the requested range.
- Exact runtime semantics of each field are not fully defined by this generated header. They must be resolved from hardware documentation, generated register databases, IRQ source-id headers, and the consuming DC/DMUB register access code.
- Register offsets and base indices are not present in this shift/mask header and must be paired from `dcn_3_5_1_offset.h`.
