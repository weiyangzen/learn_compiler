# Chunk Research: chunk_9bf271e2bc6a_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`  
Line range: 12041-14359

## Scope

This chunk is a generated AMD DCN 3.1.4 register shift/mask header segment. It contains only C preprocessor `#define` constants for register bit positions and bit masks. There are no functions, structs, enums, storage definitions, includes, or executable statements in this line range.

The effective API exported by this chunk is the set of macro names following the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are intended for register field packing, extraction, write-masking, interrupt status decoding, interrupt destination routing, timeout diagnostics, and DMCUB memory-region programming elsewhere in the AMDGPU display driver.

## Register And Macro Families

The chunk starts in the middle of the `DISP_INTERRUPT_STATUS` register family. Lines 12041-12044 are mask definitions for base display interrupt status fields whose corresponding shift definitions are in the previous chunk. The first complete block in this chunk is `DISP_INTERRUPT_STATUS_CONTINUE` at line 12045.

Major visible macro groups:

- `DISP_INTERRUPT_STATUS_CONTINUE` through `DISP_INTERRUPT_STATUS_CONTINUE25` at lines 12045-13019. These define display interrupt status continuation registers and a chained continuation bit, usually bit 31, that points to the next status register.
- `DC_GPU_TIMER_START_POSITION_VREADY`, `DC_GPU_TIMER_START_POSITION_FLIP`, `DC_GPU_TIMER_START_POSITION_V_UPDATE_NO_LOCK`, and `DC_GPU_TIMER_START_POSITION_FLIP_AWAY` at lines 12809-12868. These define packed 3-bit start-position fields for display pipes/timing domains D1-D8.
- Interrupt destination-routing registers at lines 13020-13936, including `DCCG_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST`, `DCPG_INTERRUPT_DEST`, `MMHUBBUB_INTERRUPT_DEST`, `WB_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST`, `DPP_PERFCOUNTER_INTERRUPT_DEST`, `MPC_INTERRUPT_DEST`, `OPTC_INTERRUPT_DEST`, `OTG*_INTERRUPT_DEST`, `DIG_INTERRUPT_DEST`, `I2C_DDC_HPD_INTERRUPT_DEST`, `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, `DSC_INTERRUPT_DEST`, and `HPO_INTERRUPT_DEST`.
- `DMCUB_RBBMIF_SEC_CNTL` under `addressBlock: dce_dc_dmu_fgsec_dispdec` at lines 13937-13944. This defines DMCUB RBBMIF trust-level and source-id fields.
- RBBMIF timeout/status/disable diagnostics under `addressBlock: dce_dc_dmu_rbbmif_dispdec` at lines 13945-14064, including timeout delay, timeout source/status, timeout acknowledge/mask, per-client timeout-disable bits for clients 0-38, and invalid-access status flags.
- DMCUB region programming under `addressBlock: dce_dc_dmu_dmcub_dispdec` at lines 14065-14254. This covers region offsets/high offsets, top-address fields with enable bits, and region 3 code-window base/top/offset fields for CW0-CW7.
- DMCUB interrupt enable/ack/status blocks starting at lines 14255, 14294, and 14333. The chunk ends while defining `DMCUB_INTERRUPT_STATUS`.

## API Semantics

The macros are low-level hardware ABI constants. Callers are expected to use them with register helper macros or inline accessors elsewhere in the driver, for example by shifting a field value by `__SHIFT`, masking with `_MASK`, or testing whether a status bit is set.

The `DISP_INTERRUPT_STATUS_CONTINUE*` groups expose status bits for:

- OPTC/OTG timing events, underflow events, vertical interrupts, DRR timing updates, V update/vstartup/vready events, CPU self-service, and GSL vsync gaps.
- DIG/DisplayPort fast-training and video-stream-disable interrupts for DIGB through DIGH in this chunk.
- HPD, AUX, I2C/DDC, audio endpoint, and DCIO/DIO related events.
- DCCG, DMU, DIO, WB, DPP, MPC, HUBBUB, HUBP, DSC, and HPO perfmon counter interrupts.
- DCPG power domain up/down events, ABM ready/update events, DMCUB mailbox/timer/general data interrupts, DMCUB undefined-address and whitelist-invalid-access faults, DPIA interrupts, and MMHUBBUB warmup.

The interrupt destination groups expose one bit per interrupt source to route or classify interrupt delivery. Most field names are the same as their status counterparts with `_DEST` added, so downstream code can configure destination policy using the same hardware source vocabulary used for status decoding.

The DMCUB/RBBMIF groups expose control and diagnostic state for DMCUB bus interface security, timeout handling, invalid access reporting, DMCUB memory window address ranges, and DMCUB interrupt enable/ack/status handling.

## Control Flow

There is no software control flow in this chunk. The relevant control-flow model is hardware/event flow encoded in bit layouts:

- The display interrupt status registers form a continuation chain. `DISP_INTERRUPT_STATUS` bit 31 continues into `DISP_INTERRUPT_STATUS_CONTINUE`, and each complete `DISP_INTERRUPT_STATUS_CONTINUE*` block in this chunk commonly has a bit 31 mask named for the next continuation register. Consumers must follow these continuation bits to discover whether later status registers contain pending events.
- Interrupt source status and interrupt destination registers mirror each other by subsystem. A typical driver path will decode a pending source bit from a `DISP_INTERRUPT_STATUS_CONTINUE*` register, then use the corresponding `*_INTERRUPT_DEST` bit to determine or program where that source is routed.
- DMCUB interrupt control is split into enable, acknowledge, and status registers. The visible convention is that a bit name in `DMCUB_INTERRUPT_ENABLE` enables an interrupt, the aligned bit in `DMCUB_INTERRUPT_ACK` acknowledges it, and the aligned bit in `DMCUB_INTERRUPT_STATUS` reports it. The chunk ends before the full status/type family is visible.
- RBBMIF timeout state flows from configuration (`RBBMIF_TIMEOUT`), through status (`RBBMIF_STATUS`, `RBBMIF_STATUS_2`, `RBBMIF_INT_STATUS`, `RBBMIF_STATUS_FLAG`), and through masking/disable control (`RBBMIF_TIMEOUT_DIS`, `RBBMIF_TIMEOUT_DIS_2`).

## State Represented

All state is external hardware register state. This header does not own or mutate state; it describes how other code addresses state fields.

Important state fields visible in this chunk:

- Interrupt pending state across display, audio, AUX, HPD, I2C/DDC, DMCUB, HUBP/HUBBUB, WB, DPP, MPC, DSC, HPO, DCPG, and MMHUBBUB subsystems.
- Interrupt routing/destination state for DCCG, DMU, DCPG, MMHUBBUB, writeback, DCHUB, DPP perf counters, MPC, OPP, OPTC/OTG, DIG, I2C/DDC/HPD, DIO/DCIO, audio, AUX, DSC, and HPO.
- Timer start-position programming for VREADY, flip, V update without lock, and flip-away events. These registers pack multiple 3-bit domain fields into a single 32-bit register.
- RBBMIF timeout delay, request-hold timing, timed-out client bitmaps, timeout operation/read-write status, timeout ack/mask state, FIFO status, invalid-access type, and invalid-access address.
- DMCUB memory region offsets and high offsets, top-address fields, enable bits, and region 3 CW0-CW7 base/top/offset fields.
- DMCUB interrupt enable, acknowledgement, and partial status fields for timers, inbox/outbox ready/done, GPINT0-GPINT6, GPINT_IH, undefined-address faults, instruction-fetch faults, and data-write faults.

## Dependencies And Integration Points

This file is part of the AMDGPU DCN ASIC register include set. The macros are likely consumed together with register offset headers and generated register-list tables for DCN 3.1.4. The chunk itself does not include those dependencies, but its names depend on the generated naming contract shared by AMD display register-access code.

Integration points visible from naming:

- Display interrupt handlers and interrupt source tables depend on the `DISP_INTERRUPT_STATUS_CONTINUE*` masks to map hardware events to software interrupt sources.
- Interrupt routing setup depends on the `*_INTERRUPT_DEST` masks.
- DMCUB mailbox, firmware, and microcontroller support depends on `DMCUB_INTERRUPT_*` masks and DMCUB region address programming fields.
- RBBMIF diagnostics and security/error handling depend on `DMCUB_RBBMIF_SEC_CNTL`, `RBBMIF_TIMEOUT*`, `RBBMIF_STATUS*`, and `RBBMIF_INT_STATUS` fields.
- Hardware address-window programming depends on the split low/high offset fields and top-address enable bits in the `DMCUB_REGION*` blocks.

## Risks

- The chunk begins and ends mid-family. A reader using only this chunk lacks complete definitions for the preceding base `DISP_INTERRUPT_STATUS` shifts and the following `DMCUB_INTERRUPT_STATUS` completion and `DMCUB_INTERRUPT_TYPE` block.
- These constants are hardware ABI. A single incorrect shift or mask would silently target the wrong bit, causing missed interrupts, false interrupt handling, bad routing, broken DMCUB mailbox behavior, or incorrect timeout/security diagnostics.
- Many groups are highly repetitive but not fully uniform. For example, continuation registers vary in which OTG/DIG/HUBP/DPP instances appear and which bit positions are populated. Mechanical assumptions across blocks could introduce subtle instance-numbering bugs.
- Register fields are packed into 32-bit values with sparse gaps. Code that assumes dense fields or derives masks from shifts without respecting the explicit mask can corrupt neighboring fields.
- Several fields report fault, timeout, whitelist, invalid-access, or undefined-address conditions. Mishandling these bits can hide security or firmware-interface failures.
- DMCUB region top-address fields combine a 29-bit top address with an enable bit at bit 31. Updating the address without preserving the enable bit, or vice versa, can disable or misconfigure a region.

## Unresolved Cross-Chunk References

- Lines before 12041 contain the beginning of the `DISP_INTERRUPT_STATUS` block, including shift definitions for the masks visible at lines 12041-12044.
- The previous chunk likely contains file-level boilerplate, include guards, and earlier register families that establish this generated header's full context.
- The next chunk contains the remaining `DMCUB_INTERRUPT_STATUS` mask definitions beyond line 14359 and the following DMCUB interrupt type/control families.
- Consumers that map these masks to register addresses need the paired DCN 3.1.4 offset header; this chunk provides field positions only, not register addresses.
- The semantic meaning of destination bit values is not defined in this chunk. The macros identify destination fields, but the legal destination encoding/policy is determined by hardware documentation or consuming AMDGPU code outside this chunk.
