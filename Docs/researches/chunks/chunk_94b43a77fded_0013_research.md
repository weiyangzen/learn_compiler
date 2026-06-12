# Chunk Research: chunk_94b43a77fded_0013

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 30100-32593

## Scope

This chunk is a generated-style hardware register bitfield header segment. It defines C preprocessor macros for DCN 3.6.0 register field shifts and masks, primarily for OTG3 timing/output control, OTG CRC readback blocks, OPTC misc/performance monitor fields, HPD0-HPD4 hotplug fields, DP0 DisplayPort fields, and the beginning of DIG0 front-end fields. There are no functions, structs, enums, or executable statements in the chunk.

The API surface is the set of `#define` names ending in `__SHIFT` and `_MASK`. Driver code elsewhere is expected to combine these with companion register address definitions and MMIO helper macros.

## APIs And Register Groups

- `OTG3_*` macros dominate lines 30100-30943. They describe timing generator and output pipeline fields for horizontal/vertical sync, vertical total min/max/mid, DRR, trigger A/B, force-count-now, stereo, interlace, pixel readback, status counters, snapshots, interrupts, update locks, double-buffering, CRC windows/data, static screen detection, 3D structure, global sync lock, master update lock, GSL windows, vupdate keepout, global control, M constant DTO, request mode, DSC start position, pipe update status, and spare register.
- `OTG_CRC320_*` through `OTG_CRC323_*` lines 30944-31159 expose four CRC320/321/322/323 address blocks. Each block has 32-bit CRC data fields for CRC0-CRC3 color channels, with CRC0 also including `DATA_AES`.
- `GSL_SOURCE_SELECT`, `OPTC_DLPC_CONTROL`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL3`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER` lines 31160-31241 cover OPTC misc selection, display logic power control, clock gating/status, ODM memory power control and status.
- `DC_PERFMON17_*` lines 31242-31379 define a DC performance monitor instance with counter control, counter-state, perfmon control, interrupt configuration, counter high/low, and compare-value fields.
- `HPD0_*` through `HPD4_*` lines 31380-31619 define hot-plug-detect interrupt status/control, HPD control, fast train control, and toggle filter fields for five HPD instances.
- `DP0_*` lines 31620-32551 define the DisplayPort link-encoder block for DP0. Covered areas include link status, pixel format, MSA colorimetry/misc/timing, video stream enable/status, steer FIFO overflow protocol, DPHY/FEC/scrambler/training/CRC/PRBS controls, secondary data packet controls, audio M/N readback, timestamp, MSE/SAT, HBR2 pattern, CP encryption placeholder, MSO/DSC controls, secondary metadata and GSP8-GSP11 controls, ALPM/auxless ALPM controls, double-buffer status, and stream/link symbol counters.
- `DIG0_*` begins at line 32552. This chunk includes `DIG0_DIG_FE_CNTL`, `DIG0_DIG_FE_CLK_CNTL`, `DIG0_DIG_FE_EN_CNTL`, and the first fields of `DIG0_DIG_OUTPUT_CRC_CNTL`.

## Control Flow And Protocols

The chunk has no software control flow, but the register fields encode hardware sequencing protocols:

- OTG3 timing control exposes the usual programming flow: write timing and sync fields, select vertical-total min/max/mid behavior, enable or disable master output through `OTG3_OTG_CONTROL__OTG_MASTER_EN`, and observe status through `OTG3_OTG_STATUS*`, frame counters, and pipe update pending bits.
- Interrupt/status fields use repeated hardware handshakes: event/interrupt status, mask/type, and ack/clear bits appear in `OTG3_OTG_V_TOTAL_INT_STATUS`, `OTG3_OTG_INTERRUPT_CONTROL`, `OTG3_OTG_GLOBAL_SYNC_STATUS`, `OTG3_OTG_DRR_TIMING_INT_STATUS`, HPD interrupt registers, DP steer FIFO, DP video interrupt, DP DPHY CRC status, and ALPM wakeup interrupt fields.
- Double-buffer and update-lock sequencing is visible in OTG3 `UPDATE_LOCK`, `DOUBLE_BUFFER_CONTROL`, `MASTER_UPDATE_LOCK`, `GLOBAL_CONTROL*`, `VUPDATE_KEEPOUT`, `PIPE_UPDATE_STATUS`, DP0 `DP_DB_CNTL`, and GSP enable DB status fields. Consumers need to observe pending/taken/status bits before assuming an update reached hardware.
- DP0 link bring-up is represented by link training status, lane count, pixel format, video stream enable/status, M/N generation, DPHY training pattern/scrambler/FEC fields, and stream/link symbol counters. Secondary packet sending uses enable/send/pending/active/deadline-missed fields.
- HPD instances expose interrupt event handling and filter timing: status bits report plug/unplug/rx events, control bits mask/ack them, and fast-train/toggle filter fields tune detection timing.

## State

State represented by this chunk is hardware state, not C-owned memory. Notable state categories:

- Timing state: OTG3 horizontal/vertical sync, blanking, vtotal, frame/vcount/hcount counters, DRR ranges, trigger windows, stereo/interlace state, GSL windows, and DSC start position.
- Update state: OTG update locks, double-buffer pending/taken bits, master update locks, global update lock state, and vupdate keepout status.
- Interrupt state: OTG, HPD, DP video, DP DPHY CRC, GSL/global sync, DRR, and ALPM event occurrence/status/clear fields.
- CRC/readback state: OTG CRC windows and data, CRC320-323 data registers, DP DPHY CRC results, DIG output CRC control beginning, and pixel-data readback fields.
- Link/transport state: DP0 link training completion/status, DPHY FEC/scrambler/training/PRBS state, secondary packet state, MSE SAT state, ALPM state, symbol counters, and GSP send state.
- Power/clock state: OPTC clock control/status and ODM memory power control/status fields.

## Dependencies

- These definitions depend on matching register-address macros from the same generated DCN 3.6.0 ASIC register set. A `*_MASK` or `__SHIFT` macro alone does not identify an MMIO address.
- Consumers must use field names exactly as generated. Typos or historical names become ABI-like dependencies; for example `OTG3_OTG_DRR_CONTOL2` is spelled `CONTOL2` in this chunk and must be referenced that way if the generated register is used.
- The chunk assumes the AMD display driver bitfield helper convention where a field value is shifted by `__SHIFT` and masked by `_MASK`, or helper macros derive the same from the generated names.
- DP0, HPD, OTG3, OPTC, and DIG0 blocks are pipeline/instance-specific. Cross-instance code must map these names to the correct pipe/link/hpd instance rather than treating them as generic fields.

## Risks

- The chunk begins mid-register: only `OTG3_OTG_H_SYNC_A` mask macros are visible at lines 30100-30101; its comment and shift macros are outside this line range. A merged report must not infer the whole register solely from this chunk.
- The chunk ends mid-register: `DIG0_DIG_OUTPUT_CRC_CNTL` includes shifts and two masks through line 32593, but the visible `DIG_OUTPUT_CRC_DATA_SEL` field lacks its mask in this chunk.
- This file is generated hardware ABI data. Manual edits to masks, shifts, spelling, or instance prefixes can silently break register programming while still compiling.
- Many one-bit fields are named `*_MASK`, `*_ACK`, `*_CLEAR`, `*_STATUS`, or `*_PENDING`; using write-one-to-clear fields as ordinary read/write state is a likely integration bug if consumer code does not follow hardware semantics.
- Several fields are full-width `0xFFFFFFFFL` masks. Consumers must preserve unsigned width and avoid sign-extension or narrowing issues when building values.
- Repeated register templates across OTG, HPD, GSP, CRC, and DP blocks make copy/paste mistakes easy, especially mixing instance prefixes such as `OTG3`, `DP0`, `HPD4`, or `DIG0`.

## Unresolved Cross-Chunk References

- `OTG3_OTG_H_SYNC_A` is split at the chunk start; shifts and register comment are expected just before line 30100.
- `DIG0_DIG_OUTPUT_CRC_CNTL__DIG_OUTPUT_CRC_DATA_SEL_MASK` and any following DIG0 fields are expected after line 32593.
- DP0 GSP enable DB status references pending bits for `DP_SEC_GSP0` through `DP_SEC_GSP11`, but this chunk only includes explicit GSP control registers for GSP8-GSP11. GSP0-GSP7 control definitions must be resolved in adjacent chunks.
- This chunk includes HPD0-HPD4 but no HPD5 block. Whether that is absent by design or located elsewhere must be resolved outside this chunk.
- The chunk contains per-instance blocks (`OTG3`, `DP0`, `DIG0`, `HPD0-4`) whose companion address offsets and parallel instance definitions are outside this report's scope.
