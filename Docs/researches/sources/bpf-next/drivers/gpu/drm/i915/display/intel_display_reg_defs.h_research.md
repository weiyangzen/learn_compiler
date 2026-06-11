# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_reg_defs.h

Source group: `group-001654-e6ba7b10e23d`
Grouped report: `Docs/researches/groups/group-001654-e6ba7b10e23d_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_reg_defs.h`
- Purpose: small helper header that standardizes display MMIO register address construction across pipes, planes, transcoders, ports, PLLs, and PHYs.
- Important symbols: `_PIPE`, `_PLANE`, `_TRANS`, `_PORT`, `_PLL`, `_PHY`; `_MMIO_*` wrappers; `_MMIO_BASE_PIPE3`, `_MMIO_BASE_PORT3`; device-info-based helpers `_MMIO_PIPE2`, `_MMIO_TRANS2`, `_MMIO_CURSOR2`.
- Dependencies: `i915_reg_defs.h` for `_MMIO`, `_PICK_EVEN`, `_PICK_EVEN_2RANGES`, and the register type macros; indirect dependence on `INTEL_DISPLAY_DEVICE_*_OFFSET()` helpers supplied elsewhere.
- Integration role: this header is low-level infrastructure used by register-definition headers and any code that needs generation-aware register address derivation without hardcoding offsets.
- Risks: these macros encode address arithmetic only; misuse with the wrong enum/base/register constant would compile cleanly and generate wrong MMIO addresses. The helper names imply shape assumptions like even spacing or 2-range layouts.
- Study notes: this file is foundational but intentionally thin. Read it together with `i915_reg_defs.h` and the register headers that instantiate these macros to understand actual register layouts.
