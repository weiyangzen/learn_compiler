## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a partial view of an AMD DCN 3.6.0 ASIC register field header. It defines preprocessor constants for register bit shifts and masks, not executable logic. The visible region covers display hub pipeline instances `HUBP/HUBPREQ/HUBPRET` for instances 1, 2, and 3, cursor blocks, and DC perfmon blocks.

Important symbols are consistently named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The chunk includes register field layouts for surface configuration, tiling, viewport start/dimensions, request sizing, HUBP control/status, clock gating, MALL usage/status, VM/TLB controls, surface addresses, flip control/interrupts, QoS/TTU timing, cursor surface/position/metadata, read-line interrupts, and perf counter control/state/value registers.

The visible definitions are highly repetitive across pipeline instances. For example, `HUBPREQ1_*`, `HUBPREQ2_*`, and `HUBPREQ3_*` expose similar timing, VM, flip, memory-power, and status fields; `CURSOR0_1_*` and `CURSOR0_2_*` expose matching cursor programming fields; `DC_PERFMON8_*` and `DC_PERFMON9_*` expose matching performance counter fields.

Dependencies are implicit: this header is meant to be included by AMDGPU DCN display driver code that writes or reads MMIO registers using these masks and shifts, likely alongside a companion address header defining register offsets. It does not include types, functions, or local macros in the visible chunk.

Integration role: these constants form the ABI-like contract between driver source and DCN 3.6 hardware register layout. Driver code can compose register values by shifting field values by `__SHIFT` and applying `__MASK`, or decode hardware status by masking and shifting. Blocks such as `DCSURF_*`, `DCN_VM_*`, `DCSURF_FLIP_*`, `HUBPREQ_STATUS_*`, `HUBP_MALL_STATUS`, and cursor/DMDATA registers are directly relevant to scanout, page flips, memory request scheduling, cursor display, display metadata, and power/performance management.

Risks and study notes:

- This is generated or hardware-derived data; hand edits are risky because a single incorrect mask or shift can silently corrupt display programming.
- Many fields are multi-bit packed values, so callers must ensure values are range-checked before shifting.
- Several masks use high bits, including `0x80000000L`; code using signed intermediates should avoid sign-extension surprises.
- Address fields are split into low 32-bit and high 16-bit registers, so callers must preserve alignment and address width expectations.
- Status and clear fields appear in the same control registers for interrupts, flips, underflow, VM faults, and memory power state; read/modify/write code must avoid accidentally acknowledging or clearing latched events.
- The chunk starts and ends mid-file (`FL` at the beginning and truncated `#define HUBPRET...` at the end), so include guards, surrounding register families, and full file context are not visible here.
