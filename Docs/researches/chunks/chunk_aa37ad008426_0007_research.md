# Chunk Research: chunk_aa37ad008426_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 15100-17736

## Scope

This chunk is a generated DCN 4.2.0 register shift/mask header slice. It contains 2,101 preprocessor `#define` constants that describe bit positions and masks for display interrupt routing, DMCUB, MMHUBBUB/MCIF writeback, DC perfmon, Azalia/HDA audio, codec stream/endpoint indirection, and DCHUBBUB SDPIF/VM registers.

There are no callable C functions or runtime branches in this range. The practical API is the macro namespace consumed by AMD display register helper layers such as `REG_UPDATE`, `REG_SET`, `REG_GET`, `SF`, `DMUB_SF`, and `HUBBUB_SF`. Address offsets are intentionally not in this file; consumers pair these mask/shift macros with sibling DCN 4.2.0 offset headers.

The chunk starts in the middle of `DIG_INTERRUPT_DEST` and ends exactly at the final mask for `DCHUBBUB_SDPIF_MEM_PWR_CTRL`.

## APIs and Macro Families

### Interrupt destination fields

Lines 15100-15329 define the tail of display interrupt routing masks:

- `DIG_INTERRUPT_DEST` maps DIGA-DIGH video stream disable and fast training complete interrupt destination bits. The chunk only includes the last shift and all visible masks for this register.
- `I2C_DDC_HPD_INTERRUPT_DEST` covers software I2C done, DDC1-DDC6/VGA hardware done, and DDC read request destination fields. The VGA read-request field is spelled `INTERRPUT` in the generated macro names, so consumers must use the generated typo exactly.
- `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, `DSC_INTERRUPT_DEST`, `HPO_INTERRUPT_DEST`, and `DPP_INTERRUPT_DEST` expose one-bit routing fields for ALPM, DPCS TX/RX errors, HPD/HPD RX, Azalia endpoint events, AUX SW/LS done, DSC core/perfmon events, HPO ALPM wake/perfmon, and DPP histogram-ready events.

These fields feed interrupt service and mask table code rather than direct algorithms in this header.

### DMU RBBMIF security and timeout

Lines 15348-15479 cover `dce_dc_dmu_fgsec_dispdec` and `dce_dc_dmu_rbbmif_dispdec`:

- `DMCUB_RBBMIF_SEC_CNTL` defines DMCUB RBBMIF security level, trust level, and source/unit ID fields.
- `RBBMIF_TIMEOUT`, `RBBMIF_STATUS`, `RBBMIF_STATUS_2`, `RBBMIF_INT_STATUS`, `RBBMIF_TIMEOUT_DIS`, `RBBMIF_TIMEOUT_DIS_2`, and `RBBMIF_STATUS_FLAG` describe timeout delay/hold, decoded timeout clients, timeout address/op/read-write/ack/mask bits, per-client timeout-disable bits for clients 0-39, and invalid-access/read-timeout/fifo status flags.

The RBBMIF macros are state inspection and fault-control definitions. Their correctness matters when diagnosing DMCUB bus hangs or masking individual timeout clients.

### DMCUB memory regions, interrupts, and mailboxes

Lines 15480-16230 are the largest DMCUB block:

- Region address programming macros define low/high offsets and top-address/enable fields for regions 0, 1, 2, 4, 5, 6, and 7. Region 3 is represented as code-window channels `CW0` through `CW7`, each with base, top/enable, offset, and high-offset fields. Region 3 also has `DMCUB_REGION3_TMR_AXI_SPACE`.
- `DMCUB_INTERRUPT_ENABLE`, `DMCUB_INTERRUPT_ACK`, `DMCUB_INTERRUPT_STATUS`, and `DMCUB_INTERRUPT_TYPE` define timer, inbox/outbox, GPINT0-GPINT6, GPINT IH, undefined address fault, register inbox, register outbox, instruction fetch fault, data write fault, power-up trigger, and OTG resync interrupt bits.
- External interrupt and fault address registers include `DMCUB_EXT_INTERRUPT_STATUS`, `DMCUB_EXT_INTERRUPT_CTXID`, `DMCUB_EXT_INTERRUPT_ACK`, `DMCUB_INST_FETCH_FAULT_ADDR`, `DMCUB_DATA_WRITE_FAULT_ADDR`, and `DMCUB_UNDEFINED_ADDRESS_FAULT_ADDR`.
- `DMCUB_SEC_CNTL`, `DMCUB_MEM_CNTL`, `DMCUB_CNTL`, `DMCUB_CNTL2`, `DMCUB_MEM_PWR_CNTL`, `DMCUB_TIMER_CURRENT`, `DMCUB_PROC_ID`, and `DMCUB_IDLE_HYSTERESIS_CSR` expose security level/unit ID/reset/fault-clear controls, QoS, enable/reset/light-sleep/traceport controls, memory power state, timer state, processor ID, and idle hysteresis state.
- Ring/mailbox macros cover full-width base/size/read/write pointers for `DMCUB_INBOX0`, `DMCUB_INBOX1`, `DMCUB_OUTBOX0`, and `DMCUB_OUTBOX1`.
- Scratch and GPINT data registers are mostly full-width payload fields: `DMCUB_SCRATCH0` through `DMCUB_SCRATCH23`, `DMCUB_GPINT_DATAIN0` through `DMCUB_GPINT_DATAIN6`, and `DMCUB_GPINT_DATAOUT`.
- Register mailbox macros expose `HOST_INTERRUPT_CSR`, `DMCUB_REG_INBOX0_*`, `DMCUB_REG_OUTBOX0_*`, `DMCUB_REG_INBOX1_*`, `DMCUB_REG_INBOX2_*`, `DMCUB_REG_INBOX3_*`, and `DMCUB_REG_INBOX4_*` full-width data or ready/response fields.

These are consumed directly by DCN 4.2 DMUB code; for example `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c` includes this header and updates `DMCUB_INTERRUPT_ENABLE.DMCUB_GPINT_IH_INT_EN`.

### MCIF writeback and MMHUBBUB

Lines 16231-16652 define writeback and memory hub support:

- `MCIF_WB_BUFMGR_SW_CONTROL`, `MCIF_WB_BUFMGR_STATUS`, and `MCIF_WB_BUF_PITCH` cover writeback buffer manager enable, interrupt enable/ack/status, lock, address fence, current/next buffer, buffer tag, current line, and luma/chroma pitch fields.
- `MCIF_WB_BUF_1_STATUS` through `MCIF_WB_BUF_4_STATUS` and matching `STATUS2` registers repeat a four-buffer layout for active/locked/overflow/disable/mode/tag/next/line state plus new content, color depth, TMZ, per-plane overrun, and eye flag fields.
- Address and size registers define low/high Y/C addresses for buffers 1-4, luma/chroma sizes, and per-buffer width/height resolution.
- Control fields include arbitration/time-per-pixel, SCLK and NB P-state controls, debug index/data, VCE slice size, clock gating, self refresh, multi-level QoS, security level, VMID, min time-to-urgent, and TMZ.
- `dce_dc_mmhubbub_mmhubbub_dispdec` adds watermark, warmup, memory power, clock, reset, DMU error, client unit ID, warmup security, and warmup VMID fields.

These macros are used by writeback/MMHUBBUB register lists in code such as `display/dc/mmhubbub/dcn32/dcn32_mmhubbub.h`, and the DCN 4.2 resource stack includes the same generated DCN 4.2 mask header.

### DC perfmon blocks

Lines 16653-16790 define `DC_PERFMON3_*` for MMHUBBUB perfmon. Lines 16907-17044 define the parallel `DC_PERFMON4_*` block for Azalia/HDA perfmon.

Both blocks expose the same logical interface:

- `PERFCOUNTER_CNTL` selects events, counted value source, increment mode, run-enable mode, restart, interrupt enable/status, activity, and selected counter.
- `PERFCOUNTER_CNTL2` selects counted value type, hardware stop sources, count-off source, and control bank.
- `PERFCOUNTER_STATE` encodes state and selector bits for counters 0-7.
- `PERFMON_CNTL` and `PERFMON_CNTL2` drive perfmon state, report count, count-off behavior, interrupt type, clock enable, and run-enable start/stop selectors.
- `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW` expose counter interrupt status/ack bits and readable high/low counter values.

The repeated structure means consumer structs can map these registers mechanically, but the numeric instance suffix (`3` vs. `4`) is semantically tied to different hardware blocks.

### Azalia/HDA streams, controller, root, and endpoints

Lines 16791-17573 cover HDA/Azalia audio:

- `AZF0STREAM0` through `AZF0STREAM15` each provide an indirect stream index register with `AZALIA_STREAM_REG_INDEX` and `AZALIA_STREAM_REG_WRITE_EN`, plus a full-width stream data register.
- `AZ_CLOCK_CNTL`, `AZ_MEM_GLOBAL_PWR_REQ_CNTL`, and `AZ_STRAPS` describe audio clock gating/test clock/delay fields, global memory power request disable, audio port connectivity, and audio stream count straps.
- `AZALIA_CONTROLLER_CLOCK_GATING`, `AZALIA_AUDIO_DTO`, `AZALIA_AUDIO_DTO_CONTROL`, `AZALIA_SOCCLK_CONTROL`, `AZALIA_UNDERFLOW_FILLER_SAMPLE`, DMA control registers, RIRB/DP/CORB controls, global/output/input payload capabilities, stream arbitration, and CRC/control/result registers define the controller-level audio behavior.
- `AZALIA_MEM_PWR_CTRL` and `AZALIA_MEM_PWR_STATUS` define global Azalia memory power force/disable/mode/status plus input stream 0-5 memory power force/disable/state fields.
- `AZALIA_F0_CODEC_ROOT_*` macros expose codec root vendor/device/revision IDs, channel count, resync FIFO, group type, supported rates/bits, stream formats, power states, function power/reset/subsystem/converter sync, and audio port connectivity override fields.
- `AZF0ENDPOINT0` through `AZF0ENDPOINT7` provide indirect output endpoint index/data access, while `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7` provide indirect input endpoint index/data access.

The stream and endpoint macros are a classic index/data hardware API: software selects an internal HDA register number with the index field and reads or writes the data register. The masks here do not encode the meaning of the selected internal register; that interpretation lives outside this chunk.

### DCHUBBUB SDPIF and VM

Lines 17574-17736 define `dce_dc_dchubbubl_hubbub_sdpif_dispdec`:

- `DCHUBBUB_SDPIF_CFG0` exposes outstanding request, port/data/response status, request credit error and clear bits, flush/request credit enable, port control, `DF_CSTATE_DISALLOW`, and credit disconnect delay.
- `DCHUBBUB_SDPIF_CFG1` covers PRQ error detect/status/clear, force snoop, and max outstanding request fields.
- `DCHUBBUB_SDPIF_CFG2` covers dGPU address-present, host VM security level, and unit ID bitmask fields.
- `VM_REQUEST_PHYSICAL`, framebuffer base/top/offset, AGP bottom/top/base, local HBM start/end, and local HBM lock fields define VM aperture and physical-request controls.
- `DCHUBBUB_FORCE_IO_STATUS_0` and `_1` expose force-IO status, sticky/clear, pipe ID, request type, and split address fields.
- Per-pipe security/noalloc fields cover pipe 0-3 for base pipe security, noalloc, DM data, DCC metadata, cursor0, 3DLUT, and GPUVM accesses.
- `SDPIF_REQUEST_RATE_LIMIT` and `DCHUBBUB_SDPIF_MEM_PWR_CTRL` define request throttling and SDPIF memory power controls.

DCN hubbub code consumes these fields through generated register tables; for example `display/dc/hubbub/dcn42/dcn42_hubbub.c` updates `DCHUBBUB_SDPIF_CFG0.SDPIF_PORT_CONTROL`.

## Control Flow

There is no executable control flow in this chunk. The compile-time flow is:

1. The preprocessor exposes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants.
2. Display driver register-table macros collect these constants into per-block `shift` and `mask` structs.
3. Runtime helpers combine register offsets from offset headers with these masks/shifts to perform read-modify-write, set, get, interrupt mask, and status operations.

The main implicit ordering is by hardware address block: interrupt destination fields first, then DMU/DMCUB, writeback/MMHUBBUB, perfmon, Azalia/HDA, and SDPIF/VM.

## State and Data Mutations

This header mutates no runtime state. It defines compile-time constants that allow other code to mutate hardware state safely.

Important hardware state represented by the constants includes:

- Interrupt routing state for DIG, I2C/DDC, DIO, DCIO, HPD, AZ, AUX, DSC, HPO, and DPP events.
- DMCUB firmware-visible memory regions, secure levels, interrupts, timers, scratch registers, GPINT payloads, and mailbox rings.
- RBBMIF timeout masks/status, fault addresses, and invalid-access flags.
- Writeback buffer manager state, writeback buffer addresses/sizes/resolution, VMID/security/TMZ, warmup, watermark, memory power, and clock/reset state.
- Perfmon counter selection, run state, interrupt status/ack, and counter values.
- HDA stream/endpoint indirect register selection, Azalia controller DMA/CRC/clock/power state, codec root parameters, and port connectivity overrides.
- SDPIF credit/port/request status, VM aperture configuration, per-pipe security levels, noalloc flags, request rate limiting, and SDPIF memory power control.

## Dependencies

This chunk depends on the surrounding generated register ecosystem:

- Register address offsets and base indices from sibling DCN 4.2.0 offset headers, not from this mask header.
- Register access helper macros and structs in the display stack, including `REG_UPDATE`, `REG_SET`, `REG_GET`, `SF`, `DMUB_SF`, `HUBBUB_SF`, `SR`, and related per-block register lists.
- DCN 4.2 consumers that include `dcn/dcn_4_2_0_sh_mask.h`, including DMUB, IRQ, GPIO, clock manager, and resource code.
- Shared hardware semantics from AMD's generated register database. The header gives bit geometry only; it does not define legal field values, reset defaults, sequencing requirements, or side effects.
- Cross-generation code that reuses macro names and helper structures from older DCN/DCE files. Many names in this chunk match DCN 3.x and DCE-era blocks but may have DCN 4.2-specific additions such as `DF_CSTATE_DISALLOW` in `DCHUBBUB_SDPIF_CFG0`.

## Risks and Edge Cases

- The chunk starts mid-register at `DIG_INTERRUPT_DEST`, so any per-register audit must include the preceding chunk for the complete shift list and register comment.
- Generated spellings are API: `DC_I2C_DDCVGA_READ_REQUEST_INTERRPUT_DEST` contains a typo. Correcting it locally would break code expecting the generated name.
- Several registers use full-width `0xFFFFFFFFL` masks. Consumers must avoid shifting by 32 or assuming a narrower signed type when extracting these fields.
- Some masks use the high bit, such as `0x80000000L`. Code should keep values unsigned or use existing AMD helper macros to avoid signed-long surprises on unusual build assumptions.
- Repeated register families are easy to mis-index. Examples include DMCUB region windows, MCIF writeback buffers 1-4, perfmon3/perfmon4, Azalia streams 0-15, and endpoints/input endpoints 0-7.
- Indirect index/data registers (`AZF0STREAM*`, `AZF0ENDPOINT*`, `AZF0INPUTENDPOINT*`) require sequencing outside this chunk. The masks alone do not protect against reading stale data or writing the wrong indirect index.
- Several fields are status/ack/clear style bits, including DMCUB interrupts, RBBMIF timeout ack, MCIF writeback interrupts, perfmon interrupt acks, Azalia CRC completion, and SDPIF error clears. Consumers must respect write-one-to-clear or hardware-specific semantics from the programming guide and existing driver code.
- Region and aperture fields split addresses across low/high registers or mask off alignment bits. Incorrect composition can silently truncate DMCUB or SDPIF/VM addresses.
- Per-pipe SDPIF security fields in this chunk cover pipe 0-3 only; other pipe coverage, if present for this ASIC, would be outside this range.
- This generated header is likely regenerated from hardware XML/database inputs. Manual edits would be fragile and could desynchronize masks from offsets and driver tables.

## Unresolved Cross-Chunk References

- The complete `DIG_INTERRUPT_DEST` register definition begins before line 15100, so its earlier shift fields are outside this chunk.
- The register address definitions for all macros in this range are outside this file or outside this chunk; this report sees only masks/shifts.
- Legal enumerated values for fields such as security levels, trust levels, interrupt destination values, perfmon event selectors, Azalia stream indices, memory power states, and SDPIF response statuses are not visible here.
- Hardware reset values, access permissions, volatile/clear-on-read behavior, and write-one-to-clear behavior are not encoded in the generated mask names.
- DMCUB firmware protocols for mailbox payloads, scratch register meanings, GPINT messages, and region assignments are implemented in DMUB firmware/driver code outside this header.
- MCIF writeback programming order, buffer ownership semantics, and interrupt handling are in DWB/MMHUBBUB implementation files outside this chunk.
- HDA/Azalia codec verbs and indirect endpoint/stream register maps are not visible in this chunk.
- SDPIF and VM aperture sequencing depends on hubbub/resource code and platform memory-management setup outside this chunk.
- The next source chunk likely continues after `DCHUBBUB_SDPIF_MEM_PWR_CTRL`; any following SDPIF, hubbub, or unrelated register families are not covered here.

## Research Notes

This is a generated hardware contract rather than hand-written control logic. The most important maintenance rule is to treat the macro names, shifts, and masks as a coupled ABI with the offset headers and AMD display helper structs. Any behavioral analysis of a specific register write must follow the consumer path from a DCN 4.2 source file through the generated register table into these mask/shift macros.
