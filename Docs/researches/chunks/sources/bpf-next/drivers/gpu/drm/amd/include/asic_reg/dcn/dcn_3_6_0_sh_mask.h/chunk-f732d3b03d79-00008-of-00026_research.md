## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a hardware register field map for AMD DCN 3.6 display blocks. It contains only preprocessor constants: `__SHIFT` values and `_MASK` bitmasks for fields inside memory-mapped display registers. No functions, structs, includes, or executable logic are visible.

Important visible register groups:

- `CM3_CM_GAMCOR_RAMB_REGION_*`: gamma correction RAM B region LUT offset and segment-count fields for regions 16-33, plus CM3 color-management controls such as HDR multiplier, memory power control/status, dealpha, coefficient format, debug index/data, and DPP CRC result channels.
- `DPP_TOP3_*`: DPP top-level clock gate, soft reset, CRC control, and host read-rate fields for DPP instance 3.
- `DC_PERFMON14_*` and `DC_PERFMON15_*`: display performance monitor counter control, state, interrupt/status, high/low value, and run-control fields.
- `MPCC0_*` through `MPCC3_*`: MPC compositor channel selectors, OPP routing, blend mode, stereo mode, update lock, gains, background color, memory power state, and status.
- `MPC_*`: global MPC clock/reset, CRC, perfmon event enable, bypass background color, pending-update status, vupdate lock sets, CRC results, and DWB mux fields.
- `MPCC_OGAM0_*`, `MPCC_OGAM1_*`, and partial `MPCC_OGAM2_*`: output gamma LUT controls, RAM A/B piecewise-linear region programming, offsets, start/end/slope/base fields, gamut remap mode/format, and gamut remap coefficient pairs.

Dependencies are implicit rather than included in this chunk: these masks/shifts are meant to be paired with matching register address definitions and register read/modify/write helper macros elsewhere in the AMD DRM display driver. The naming convention encodes block instance and register field identity, so call sites can program fields without hard-coding bit positions.

Integration role is hardware-facing and ABI/binary-tooling-relevant: these constants define the binary layout of register writes sent to DCN 3.6 display hardware. Incorrect values can alter clocks, resets, CRC capture, performance counters, blending, gamma LUTs, gamut remap, power state, or update-lock behavior.

Risks and study notes:

- The chunk begins mid-definition and ends mid-definition, so the surrounding header guard, includes, and complete `MPCC_OGAM2` block are not visible.
- Many blocks are mechanically repeated across instances; review changes by pattern comparison because a one-bit copy/paste mismatch would compile cleanly but program the wrong hardware field.
- Masks such as `0xFFFFFFFFL`, `0xFFFF0000L`, and `0x80000000L` should be handled through the driver’s established register macros to avoid signedness or width surprises.
- The LUT region fields use a stable packing pattern: low region offset at bits `0:8`, low segment count at `12:14`, high region offset at `16:24`, high segment count at `28:30`.
- MPCC and OGAM blocks are instance-indexed; when studying call sites, track whether code uses per-instance register tables rather than directly selecting these suffixed macro names.
