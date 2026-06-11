# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_reg_defs.h

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_reg_defs.h`
- Purpose: lightweight typed wrapper layer for register offsets and common register tuples.
- Important symbols/config: `i915_reg_t`, `i915_mcr_reg_t`, `_MMIO()`, `MCR_REG()`, `INVALID_MMIO_REG`, `_Generic` accessor `i915_mmio_reg_offset()`, equality/validity helpers, `struct i915_irq_regs` and `struct i915_error_regs`.
- Dependencies/integration: includes `drm/intel/pick.h` and `drm/intel/reg_bits.h`; used by register definition headers to keep offsets type-safe and to package IMR/IER/IIR and EMR/EIR sets.
- Risks/study notes: type safety is only offset-level; these wrappers do not encode access domain or side effects. `i915_mmio_reg_valid()` treats offset `0` as invalid by convention.
