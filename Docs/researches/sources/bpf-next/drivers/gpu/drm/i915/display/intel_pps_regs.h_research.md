# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pps_regs.h

Source group: `group-001665-2e90f9be8e12`
Grouped report: `Docs/researches/groups/group-001665-2e90f9be8e12_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pps_regs.h`
- Purpose: register and bitfield definitions for panel power sequencer MMIO blocks.
- Important symbols/configuration: base addresses `PPS_BASE`, `VLV_PPS_BASE`, `PCH_PPS_BASE`; register constructors like `PP_STATUS`, `PP_CONTROL`, `PP_ON_DELAYS`, `PP_OFF_DELAYS`, `PP_DIVISOR`; and field constants such as `PP_ON`, `PP_SEQUENCE_*`, `EDP_FORCE_VDD`, `EDP_BLC_ENABLE`, `PANEL_POWER_ON`, and delay masks.
- Dependencies: only `intel_display_reg_defs.h` for MMIO and field macros.
- Integration role: low-level ABI between `intel_pps.c` and display hardware; all sequencing/status logic in the implementation is expressed through these fields.
- Risks: some semantics vary by platform. Notably, power-cycle delay lives in `PP_CONTROL` (`BXT_POWER_CYCLE_DELAY_MASK`) on BXT/GLK/CNP+ style paths instead of `PP_DIVISOR`, and port select encoding differs between legacy/PCH/VLV.
- Study notes: pair this with `intel_pps_get_registers()` and `pps_init_registers()` in `intel_pps.c`; those functions show which fields are live on which platform families.
