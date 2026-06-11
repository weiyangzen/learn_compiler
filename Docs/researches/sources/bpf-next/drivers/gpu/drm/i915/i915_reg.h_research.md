# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_reg.h

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_reg.h`
- Purpose: central MMIO register catalog for i915 GT/display/firmware interaction; this excerpt spans reset, stolen-memory, IOSF sideband, fence registers, ring bases, HECI/GSC, interrupt blocks, clock gating, power/perf and vGPU-related registers.
- Important symbols/config: `_MMIO(...)`-wrapped register constants, generation/platform-specific masks (`GEN6_`, `GEN11_`, `MTL_`, `XEHP_`), ring base constants (`RENDER_RING_BASE`, `GEN11_BSD*_RING_BASE`, `MTL_GSC_RING_BASE`), grouped IRQ descriptors via `I915_IRQ_REGS(...)`, and the style-guide block documenting naming/bitfield conventions.
- Dependencies/integration: depends on [`i915_reg_defs.h`](#sourcesbpf-nextdriversgpudrmi915i915_reg_defsh) for typed register wrappers and on `display/intel_display_reg_defs.h` plus `drm/intel/reg_bits.h` macros transitively for bitfield helpers. Consumed by uncore/register access code and engine/display/firmware subsystems.
- Risks/study notes: highly generation-sensitive; wrong macro choice can silently program the wrong offset/bit layout. The file intentionally mixes older raw shift/mask style with newer `REG_BIT/REG_GENMASK/REG_FIELD_PREP` style, so readers should not “normalize” semantics by assumption.
