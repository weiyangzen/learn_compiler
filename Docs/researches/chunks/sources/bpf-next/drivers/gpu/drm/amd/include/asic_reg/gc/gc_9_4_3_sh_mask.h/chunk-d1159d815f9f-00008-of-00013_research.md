## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 9.4.3 shader/graphics blocks. It contains only preprocessor constants: each register field is represented by a `__SHIFT` value and a matching `_MASK` value, intended for packing/unpacking 32-bit hardware register values.

Important visible register groups:

- `TCP_*`: texture cache / UTCL1 status and control fields, including fault/retry/PRT/timeout status bits, DSM error injection controls, and perf counter filters.
- `GDS_*`: Global Data Share configuration for VMID-indexed base/size, GWS resource assignment/reset, ordered append masks, context switch counters, clock/power-gating-related enhancement bits, and compute wave ID limit.
- `RAS_*`: reliability/availability/serviceability signature control, mask, and signature registers for several graphics sub-blocks.
- `DB_*`: depth buffer render control, count control, depth/stencil view/info/base/clear registers, override controls, DFSM control, and stencil operations.
- `PA_SC_*` / `PA_CL_*` / `PA_SU_*`: scan converter, viewport scissor/Z range, raster config, clip rects, edge rules, viewport transforms, user clip planes, and screen offsets.
- `CB_*`: color buffer target/shader masks, blend constants, and DCC control.
- `CP_*`: command processor context fields for perfmon, pipe ID, ring ID, and VMID.
- `SPI_PS_INPUT_CNTL_N`: repeated pixel shader input control definitions for inputs `0` through at least `19`, with fields for offset, default values, interpolation flags, point-sprite handling, duplication, FP16 interpolation, and attribute validity.

Dependencies are implicit rather than expressed here: consumers need the corresponding register address header and standard C preprocessor inclusion. This file does not define helper functions or types; it supplies ABI-sensitive numeric constants used by AMDGPU driver code when programming hardware registers.

Integration role: this header is part of the low-level DRM AMD register definition surface. Driver code can combine masks and shifts to construct register writes, decode register reads, initialize GPU state, configure graphics pipeline state, collect performance counters, or handle error/status reporting for this ASIC generation.

Risks:

- Values are hardware-contract constants; incorrect masks or shifts would directly misprogram registers.
- Many repeated VMID, viewport, and shader-input definitions are mechanically similar, so copy/generation errors are hard to spot by eye.
- Some masks cover full 32-bit values with `0xFFFFFFFFL`; signedness/width assumptions matter when used in expressions.
- The chunk begins and ends mid-file, so include guards, address definitions, generation metadata, and later fields are not visible.
- Fields named `UNUSED` still have masks; consumers should avoid treating them as writable semantics without hardware documentation.

Study notes:

- The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `__SHIFT` gives the bit offset; `_MASK` gives the already-positioned bit mask.
- Repeated numbered blocks indicate array-like hardware register banks, but this header exposes them as individual macros.
- This file is data-like source: correctness is about matching the ASIC register specification, not algorithmic behavior.
