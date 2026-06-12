# Chunk Research: chunk_f113ae47e9ab_0011

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 25271-27736

## Scope And Role

This chunk is part of a generated AMDGPU DCN 3.2.1 ASIC register shift/mask header. It exposes C preprocessor constants for register bitfield positions (`__SHIFT`) and bit masks (`_MASK`) rather than executable functions, structs, or runtime state. The visible range covers the tail of the OTG1 timing-generator block, complete OTG2 and most OTG3 timing-generator mask definitions, a small shared OPTC miscellaneous block, and the beginning of HPD0 hot-plug-detect definitions.

The file is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c`, and these generated names are normally consumed through AMD display register helper macros that combine register addresses from sibling headers with shifts and masks from this file.

## Visible APIs

The public API surface in this chunk is a large macro namespace:

- `OTG1_*` macros from the middle of `OTG1_OTG_V_TOTAL_INT_STATUS` through `OTG1_OTG_SPARE_REGISTER`.
- `OTG2_*` macros for the `dce_dc_optc_otg2_dispdec` address block, from `OTG2_OTG_H_TOTAL` through `OTG2_OTG_SPARE_REGISTER`.
- `OTG3_*` macros for the `dce_dc_optc_otg3_dispdec` address block, from `OTG3_OTG_H_TOTAL` through `OTG3_OTG_SPARE_REGISTER`.
- Shared OPTC miscellaneous macros under `dce_dc_optc_optc_misc_dispdec`: `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL3`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`.
- HPD0 hot-plug macros at the start of `dce_dc_dio_hpd0_dispdec`: `HPD0_DC_HPD_INT_STATUS`, `HPD0_DC_HPD_INT_CONTROL`, `HPD0_DC_HPD_CONTROL`, and the shift-only portion of `HPD0_DC_HPD_FAST_TRAIN_CNTL`.

Each register field generally has a pair of macros:

- `<REGISTER>__<FIELD>__SHIFT` gives the low bit offset in the 32-bit register.
- `<REGISTER>__<FIELD>_MASK` gives the already shifted field mask.

Important visible field families include timing totals and sync windows, trigger A/B controls, force-count and flow controls, interlace/stereo/snapshot status, vertical interrupt positions, CRC windows/data/masks, static-screen and 3D-structure controls, global sync and global update controls, DRR timing status and limits, DSC start position, pipe update status, ODM memory power controls, and HPD interrupt/sense/timer controls.

## Control Flow

There is no C control flow in this chunk. The effective control flow is deferred to call sites that use these macros to read, write, mask, or compose MMIO register values. The hardware sequencing implied by the macro groups is:

- OTG timing programming uses horizontal/vertical total, blank, sync, and timing-control fields before enabling or updating a timing generator.
- OTG status and interrupt fields expose current blanking/sync/update state, frame counters, vertical interrupt positions, and explicit clear/ack/mask fields.
- Trigger, global-sync, global-lock, GSL, DRR, and manual-flow fields coordinate synchronized timing updates across pipes.
- CRC and readback fields support display test/validation paths.
- ODM and OPTC clock/power fields influence display output memory and clock gating behavior.
- HPD fields expose connector sense, delayed sense, RX interrupt status, interrupt acknowledgement, enable bits, and debounce/timer configuration.

## State Model

The macros do not store software state. They describe bit positions for hardware state in DCN registers:

- Status fields: examples include `OTG*_OTG_STATUS__OTG_V_BLANK_MASK`, `OTG*_OTG_STATUS_POSITION__OTG_VERT_COUNT_MASK`, `OTG*_OTG_PIPE_UPDATE_STATUS__OTG_FLIP_PENDING_MASK`, and `HPD0_DC_HPD_INT_STATUS__DC_HPD_SENSE_MASK`.
- Control fields: examples include `OTG*_OTG_CONTROL__OTG_MASTER_EN_MASK`, `OTG*_OTG_UPDATE_LOCK__OTG_MASTER_UPDATE_LOCK_MASK`, `OTG*_OTG_DOUBLE_BUFFER_CONTROL` fields, `ODM_MEM_PWR_CTRL__ODM_MEM*_PWR_FORCE_MASK`, and `HPD0_DC_HPD_CONTROL__DC_HPD_EN_MASK`.
- Interrupt/ack fields: examples include `OTG*_OTG_V_TOTAL_INT_STATUS` event/int/ack/mask fields, `OTG*_OTG_DRR_TIMING_INT_STATUS` occurred/int/clear/mask/type fields, and `HPD0_DC_HPD_INT_CONTROL__DC_HPD_INT_ACK_MASK`.

Many fields are repeated exactly across OTG1, OTG2, and OTG3 prefixes, implying per-pipe hardware instances with parallel layout. Shared names without an OTG instance prefix in the OPTC miscellaneous block likely represent common display-controller control registers rather than per-OTG copies.

## Dependencies And Integration

This chunk depends on the surrounding generated header for the include guard, other address blocks, and fields split across chunk boundaries. It is not useful alone; consumers also need register offset definitions from matching DCN 3.2.1 offset headers and the AMD display register access helpers.

The macro naming contract is the main integration point. AMD display code commonly builds per-generation register tables and field tables by token-pasting register and field names. A rename, missing suffix, or wrong mask width here can break compilation or silently corrupt register programming. The visible header also mirrors older and newer DCN generated headers, so cross-version consistency is part of its API contract.

## Risks

- Incorrect shift or mask constants can cause MMIO writes to touch the wrong hardware bits, with symptoms ranging from bad modesets and missed vblank/DRR events to display hangs.
- Because the macros are generated and repetitive, copy-generation errors across OTG instances may compile cleanly while affecting only one pipe.
- Boundary-split register definitions are risky for chunked research: the first visible line omits the initial `OTG1_OTG_V_TOTAL_INT_STATUS__OTG_SET_V_TOTAL_MIN_EVENT_OCCURRED__SHIFT` line, and the last visible register omits all `HPD0_DC_HPD_FAST_TRAIN_CNTL` mask macros.
- Some register names appear shared (`ODM_MEM_PWR_CTRL`, `OPTC_CLOCK_CONTROL`) rather than instance-prefixed, so consumers must match them to the correct address block and not assume every macro is per-OTG.
- The header provides no type safety; all correctness depends on call-site use of the right register/field pair.

## Unresolved Cross-Chunk References

- The start of `OTG1_OTG_V_TOTAL_INT_STATUS` is in the previous chunk: line 25270 defines `OTG1_OTG_V_TOTAL_INT_STATUS__OTG_SET_V_TOTAL_MIN_EVENT_OCCURRED__SHIFT`, while this chunk starts at the following interrupt/ack/mask fields.
- Earlier OTG1 timing definitions, including `OTG1_OTG_H_TOTAL`, blank/sync setup, `OTG1_OTG_V_TOTAL`, min/max/mid, and `OTG1_OTG_V_TOTAL_CONTROL`, are outside this chunk and are needed for a complete OTG1 block summary.
- The `HPD0_DC_HPD_FAST_TRAIN_CNTL` register continues in the next chunk with its mask definitions at lines 27737-27740, followed by `HPD0_DC_HPD_TOGGLE_FILT_CNTL` and HPD1 blocks.
- The final merged file report should reconcile this chunk with adjacent chunks that cover the rest of the HPD blocks and the surrounding include guard/generation context.
