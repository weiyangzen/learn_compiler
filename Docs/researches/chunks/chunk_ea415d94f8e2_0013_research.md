# Chunk Research: chunk_ea415d94f8e2_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 30222-32647

## Scope

This chunk is a generated AMD DCN 3.1.5 register-field shift/mask header segment. It exports preprocessor constants only; there are no C functions, structs, runtime branches, or local variables. Within this range there are 2166 `#define` entries: 1080 `__SHIFT` constants and 1086 `_MASK` constants.

The range starts in the middle of `OTG3_OTG_STATIC_SCREEN_CONTROL`, containing only the latter mask macros for that register, and ends in the middle of `DP1_DP_SEC_FRAMING1`, containing only two shift macros for that register.

## APIs And Exported Surface

The API surface is token-concatenation friendly register field metadata:

- `REGISTER__FIELD__SHIFT` gives the bit offset for a hardware register field.
- `REGISTER__FIELD_MASK` gives the aligned bit mask for the same field.
- Register block comments, such as `//DP0_DP_SEC_CNTL`, group related defines but do not affect compilation.

The visible exported register families are:

- `OTG3_*`: timing generator 3 controls, global sync status, master update locking, global swap lock, dynamic refresh rate timing, request control, DSC start position, pipe update status, and spare registers.
- `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_*`, and `OPTC_MISC_SPARE_REGISTER`: OPTC/misc display pipe selection, clock, and memory power control fields.
- `DC_PERFMON17_*`: performance counter and performance monitor control, state, threshold/current-value interrupt, and low/high counter fields.
- `HPD0_*` through `HPD4_*`: hot-plug-detect interrupt status/control, HPD control, fast training, and toggle filter fields for five HPD instances.
- `DP0_*`: a large and mostly complete DisplayPort link/stream/secondary-data-packet block, including link control, pixel format, MSA metadata, stream control, DPHY controls and CRC, fast training, secondary packet controls, MSE/MSO, DSC, DisplayPort audio, metadata, ALPM, and GSP8-GSP11 controls/status.
- `DIG0_*`: digital front-end/back-end, HDMI, AFMT, TMDS, CRC, FIFO, metadata/infoframe/generic packet, ACR, data-bypass, and disable/version fields.
- `DP1_*`: beginning of the second DisplayPort block from link control through `DP_SEC_CNTL1`, plus the first two `DP1_DP_SEC_FRAMING1` shifts.

Direct include users visible in this repository include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c`, both including this header with `dcn_3_1_5_offset.h`. Consumers typically use helper macros such as `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)` to concatenate register and field tokens into these definitions.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is indirect:

- Driver code selects register addresses from the paired offset header and field metadata from this shift/mask header.
- Register helper macros compose writes, reads, interrupt clears, status tests, and packed field updates using the exported shift/mask constants.
- Hardware-side state changes are implied by field names such as `*_INT_STATUS`, `*_EVENT_CLEAR`, `*_ACK`, `*_PENDING`, `*_STATUS`, and `*_BUSY`, but this chunk does not implement those semantics.

## State Model

The represented state is hardware register state, encoded as immutable C preprocessor constants. Important visible state categories include:

- OTG timing/synchronization state: startup/update/ready event bits, global sync status, update locks, GSL windows, DRR timing events, and static-screen controls.
- Interrupt and event state: HPD interrupt status/control bits, OTG DRR events, DP video interrupt control, DP fast-training completion status, HDMI packet collisions, and perfmon threshold/current-value interrupt fields.
- Link/stream programming state: DP link control, pixel encoding, MSA fields, DPHY training/test/CRC, scrambling, FEC, MSE/MSO stream allocation, DSC control, ALPM, and secondary data packet scheduling.
- HDMI/TMDS/DIG state: HDMI deep color/control/status, audio/ACR/VBI/infoframe/generic packet controls, AFMT enable, DIG FE/BE control, TMDS balancing/control characters, FIFO status, and output CRC.
- Memory/power state: `ODM_MEM_PWR_CTRL*` and `ODM_MEM_PWR_STATUS` fields configure or expose memory power modes for ODM-related resources.

All constants are compile-time literals with `L` suffixes. Any state mutation happens in external register-access code, not here.

## Dependencies

This chunk depends on consistency with:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h` for matching register offsets and base-index macros.
- DCN 3.1.5 register access helper macros that expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings.
- Higher-level AMD display modules that define register lists, field lists, IRQ sources, and DMUB/DC service wrappers.
- Hardware register documentation or generator inputs that define the authoritative field positions.

Several patterns are repeated across instances (`HPD0`-`HPD4`, `DP0` and `DP1`, generic packet slots, GSP slots). Consumers may rely on this regular naming to build per-instance tables.

## Risks

- Boundary risk: the chunk begins after the `OTG3_OTG_STATIC_SCREEN_CONTROL` shift macros and first mask, and ends before the `DP1_DP_SEC_FRAMING1` masks. A merged report must combine neighboring chunks to avoid treating those registers as incomplete.
- Generated-header drift: a wrong bit shift or mask compiles cleanly but can program incorrect hardware bits, causing display timing, link training, interrupt, HDMI packet, or power-state failures.
- Token naming sensitivity: helper macros require exact register and field names. Renaming, case changes, or dropping double underscores would be build-breaking.
- Parser ambiguity: fields whose names contain `MASK` generate symbols like `*_MASK_MASK`; automated analysis must distinguish the field name from the suffix.
- Repeated blocks can hide copy/paste or generator errors. DP0 is mostly complete in this chunk, while DP1 is partial and should not be assumed complete from this chunk alone.
- Many status/clear/ack fields likely have hardware-specific read/clear behavior inferred from names, but this header does not document write-one-to-clear, sticky, or side-effect semantics.

## Unresolved Cross-Chunk References

- Prior chunk needed: full `OTG3_OTG_STATIC_SCREEN_CONTROL` definition, especially all `__SHIFT` macros and `OTG_STATIC_SCREEN_EVENT_MASK_MASK`, appears before line 30222.
- Next chunk needed: `DP1_DP_SEC_FRAMING1` masks and subsequent DP1 secondary-packet/audio/MSE/MSO/DSC fields continue after line 32647.
- Offset/header pairing needed: this chunk names fields but not register addresses; complete understanding requires the matching `dcn_3_1_5_offset.h` entries.
- Consumer mapping needed: this chunk does not show which fields are selected by `DMUB_DCN315_FIELDS()`, IRQ tables, or display-core link/stream code.
