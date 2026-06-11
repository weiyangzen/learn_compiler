## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`

This chunk is a register bitfield catalog for AMD DCN 2.1 display hardware. It defines `__SHIFT` and `__MASK` macros only, grouped by `addressBlock` comments, so driver code can pack/unpack MMIO register fields without hardcoding bit positions. The chunk covers display-pipeline blocks rather than control flow: MPC output CSC coefficients, DC perfmon counters, ABM/backlight registers, FMT/DPG/OPP/CRC blocks for pipes `0..5`, DSC remap controls, ODM input blocks, and the beginning of OTG timing registers.

Important symbols/configuration patterns:
- Naming is uniform: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Many registers pack two 16-bit fields into one 32-bit register, e.g. CSC coefficients, clamp bounds, colors, widths.
- `addressBlock:` comments are the main structural guide. They mark hardware sub-blocks such as `dce_dc_opp_fmt*`, `dce_dc_opp_dpg*`, `dce_dc_optc_odm*`, `dce_dc_opp_dscrm*`.
- Repeated instances `FMT0..FMT5`, `DPG0..DPG5`, `OPPBUF0..5`, `OPP_PIPE0..5`, `CRC0..5`, `ODM0..5`, `DSCRM0..5` show the same register layout replicated per output pipeline.
- Common operational bits recur across blocks: double-buffer pending, lock/update-at-frame-start, clock enable/on, interrupt status/ack, and power-state controls.

Dependencies and integration role:
- This header is usable only with matching register address definitions and the driver’s register read/modify/write helpers; by itself it supplies bit geometry, not addresses or behavior.
- It is ABI-relevant in the hardware sense: these constants define the software view of the DCN 2.1 register layout, so any mismatch breaks programming of display pipelines.
- The repeated per-instance blocks suggest higher-level driver code can share programming logic across pipes by swapping register bases while reusing the same field semantics.

Notable areas in this chunk:
- `MPC_OUT3_CSC_*`: output color-space conversion coefficients for MPC output 3, with `A` and `B` coefficient banks.
- `DC_PERFMON15_*` and `DC_PERFMON16_*`: event/counter selection, run/stop control, interrupt bits, readback state.
- `BL1_*` and `DC_ABM1_*`: adaptive backlight management, histogram/luma sampling, thresholds, sample rates, lock/readback coordination.
- `FMT[0-5]_*`: clamping, dynamic expansion, pixel encoding/subsampling, truncation/dithering, map420 memory power, stereo controls.
- `DPG[0-5]_*`: display pattern generator enable/mode, dimensions, colors, ramp/segment control.
- `OPPBUF*`, `OPP_PIPE*`, `OPP_PIPE_CRC*`: output buffer segmentation/3D params, pipe clock/bypass, CRC control/results.
- `DSCRM*`: DSC forwarding enable and OPP source selection.
- `ODM*`: segment routing into OPTC, DSC mode/bytes-per-pixel, underflow status, input clock control.
- `OTG0_*`: start of timing-generator programming for totals, blanking, sync, DRR-related vertical-total control.

Risks:
- This file is highly repetitive; copy/paste or generation errors are the main failure mode, especially across the `0..5` replicated blocks.
- The chunk begins and ends mid-definition (`efine ...` at the start, truncated `OTG0_OTG_V_BLANK_START_END` at the end), so any review of specific neighboring macros must be validated against the full file.
- Lock, pending, and frame-start-update bits are easy to misuse because many ABM/FMT/ODM/OPP registers expose buffered programming semantics.
- Similar-looking fields may have different widths (`0x3FF`, `0x1FFF`, `0xFFFF`, full `0xFFFFFFFF`), so code must not assume uniform packing.

Study notes:
- Read this file as a hardware schema, not logic.
- Start from `addressBlock` boundaries, then scan instance `0` first; later instances are usually structural clones.
- For any register use, pair the `SHIFT` with its `MASK` and verify whether the block has double-buffer or lock bits before assuming immediate effect.
- Perfmon, ABM, and OTG areas are the most behaviorally dense parts of this chunk; FMT/DPG/OPP sections are more regular and templated.
