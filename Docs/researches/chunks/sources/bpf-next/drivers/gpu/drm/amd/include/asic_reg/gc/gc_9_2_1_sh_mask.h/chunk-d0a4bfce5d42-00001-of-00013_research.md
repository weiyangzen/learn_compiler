## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is the beginning of an AMDGPU ASIC register bitfield header for GC 9.2.1. It contains only preprocessor constants: `*_SHIFT` and `*_MASK` macros describing bit positions and masks for GPU graphics-core registers. The file has a normal include guard, `_gc_9_2_1_SH_MASK_HEADER`, and an AMD MIT-style license header.

Important content is organized by visible `addressBlock` comments:

- `gc_grbmdec`: GRBM control/status/error/power/reset registers, including `GRBM_STATUS`, `GRBM_STATUS2`, per-shader-engine `GRBM_STATUS_SE0` through `SE3`, `GRBM_SOFT_RESET`, `GRBM_READ_ERROR`, `GRBM_WRITE_ERROR`, `GRBM_IOV_ERROR`, scratch registers, fence ranges, interrupt control, and UTCL2 invalidation range fields.
- `gc_cpdec`: command processor status, busy, stalled, ring/queue, instruction pointer, context, and micro-engine control fields. Key groups include `CP_CPC_STATUS`, `CP_CPF_STATUS`, `CP_BUSY_STAT`, `CP_STAT`, `CP_ME_CNTL`, `CP_MEC_CNTL`, queue thresholds, ROQ/STQ/MEQ/CEQ availability, read/write pointer stats, and header dump fields.
- `gc_padec`: primitive assembly / vertex / raster frontend fields, including `VGT_*`, `IA_*`, `WD_*`, `PA_CL_*`, `PA_SC_*`, shader-array configuration, UTCL1 control/status, binning event control, FIFO sizing, and enhancement/debug controls.
- `gc_sqdec`: shader queue / shader core fields, including `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, `SQ_REG_CREDITS`, FIFO sizes, DSM/error-injection controls, runtime config, shader memory base/config, interrupt mask/control, UTCL1 control/status, and shader trap memory address registers.

The naming convention is consistent and ABI/tooling-relevant: each field is represented as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Driver code can combine these with register offsets from companion headers to read, write, test, or compose MMIO register values. The macros use hexadecimal integer literals with an `L` suffix for masks, including full-width values such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L`.

Dependencies are intentionally minimal: this header does not include other headers and defines no types, functions, enums, or data objects. It depends on consumers knowing the corresponding register addresses and using the macros correctly with standard C preprocessor expansion.

Integration role: this is hardware-description glue for AMDGPU low-level register programming, diagnostics, reset/idling logic, command processor control, graphics pipeline configuration, cache/TLB invalidation, and debug/error reporting. It is likely consumed by generated or hand-written driver code that uses register read/modify/write helpers.

Risks and sharp edges:

- These constants must match the GC 9.2.1 hardware specification exactly; a wrong mask or shift can silently program the wrong hardware bit.
- Some fields are reserved, obsolete, debug-only, DSM, or error-injection related; accidental use can destabilize hardware behavior.
- Several masks cover multi-bit fields, so consumers must shift values before OR-ing and should mask inputs to avoid clobbering adjacent fields.
- Full-width and sign-bit masks with `L` may interact poorly with signed arithmetic on unusual build targets; consumers should treat register values as unsigned 32-bit quantities.
- This chunk ends mid-definition at `SQC_DSM_CNTL2B`, so the file view is incomplete and no conclusion should be drawn about the final include guard closure or later register blocks.

Study notes: read this header as a register map, not executable logic. The useful workflow is to pair each `*_MASK` with its `*_SHIFT`, identify the register block by nearby comments, then find consumer code that references the macro name. Registers with `STATUS`, `BUSY`, `STALLED`, `ERROR`, `CNTL`, `RESET`, `INVAL`, and `CONFIG` prefixes are especially relevant for understanding GPU bring-up, hangs, faults, cache/TLB behavior, and command processor scheduling.
