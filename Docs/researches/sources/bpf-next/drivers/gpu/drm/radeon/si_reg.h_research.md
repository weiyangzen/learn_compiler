# Research: sources/bpf-next/drivers/gpu/drm/radeon/si_reg.h

Source group: `group-001797-8e9ccbf2c39f`
Grouped report: `Docs/researches/groups/group-001797-8e9ccbf2c39f_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/si_reg.h`
- Purpose: register and bitfield definitions for SI display/surface programming, especially framebuffer layout and hotplug GPIO registers.
- Important symbols/configuration: `SI_DC_GPIO_HPD_*` define hotplug detect MMIO addresses; `SI_GRPH_CONTROL` and its `SI_GRPH_*` helpers encode surface depth, banking, tiling, macro-tile aspect, array mode, and pipe configuration. The constants effectively define the hardware ABI for display surface setup.
- Dependencies: this file is macro-only; consumers depend on it for raw register offsets and bit packing, typically alongside common Radeon MMIO helpers like `RREG32/WREG32`.
- Integration role: although separate from DPM, it provides the low-level SI register vocabulary needed elsewhere in the driver stack for display and surface programming on the same ASIC family.
- Risks: these macros are pure bit manipulation with no validation; mixing incompatible format/banking/tiling values would silently program wrong hardware state. Because values are literal hardware encodings, refactors must preserve exact shifts and masks.
- Study notes: treat this as a hardware map. The useful reading pattern is register offset first, then field encodings, then valid enumerants per field.
