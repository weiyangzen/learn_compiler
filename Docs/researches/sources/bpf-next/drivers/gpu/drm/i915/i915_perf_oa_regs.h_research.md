# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_perf_oa_regs.h

Source group: `group-001691-8902e8071aac`
Grouped report: `Docs/researches/groups/group-001691-8902e8071aac_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_perf_oa_regs.h`
- Purpose: MMIO register and bitfield definitions for Gen7/Gen8/Gen12 OA, OAG, and OAM units.
- Important symbols/configuration: control/status registers like `GEN7_OACONTROL`, `GEN8_OACONTROL`, `GEN12_OAG_OACONTROL`; buffer/head/tail registers; timer-enable/format-shift bits; OAM offset-based macros such as `GEN12_OAM_HEAD_POINTER(base)`.
- Dependencies/integration: consumed directly by `i915_perf.c` when programming or decoding OA/OAG/OAM units and when building generation-specific `i915_perf_regs`.
- Risks: these constants are ABI-to-hardware critical; wrong offsets or masks would misprogram performance units or corrupt report handling. Several macros encode register layout assumptions that `i915_perf.c` relies on for format shift and status-bit semantics.
- Study notes: useful to read alongside `struct i915_perf_regs` in `i915_perf_types.h` and the enable/disable/init functions in `i915_perf.c` to see which subsets are used on each generation.
