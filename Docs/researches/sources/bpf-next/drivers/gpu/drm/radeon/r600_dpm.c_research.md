# Research: sources/bpf-next/drivers/gpu/drm/radeon/r600_dpm.c

Source group: `group-001784-686a516b6310`
Grouped report: `Docs/researches/groups/group-001784-686a516b6310_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/r600_dpm.c`
Purpose: shared R600-family dynamic power management support: register programming helpers, thermal/power-state control, display timing helpers, and parsing of AtomBIOS PowerPlay/extended power tables into `rdev->pm.dpm`.

Important symbols/configuration:
- `r600_utc[]` and `r600_dtc[]` provide default activity thresholds, backed by constants in `r600_dpm.h`.
- `r600_dpm_print_*()` helpers decode PowerPlay classification/capability bits for diagnostics.
- `r600_dpm_get_vblank_time()` and `r600_dpm_get_vrefresh()` derive display timing from the first enabled CRTC.
- `r600_calculate_u_and_p()` and `r600_calculate_at()` compute parameters for clock/transition tuning.
- The large family of `r600_set_*`, `r600_enable_*`, and `r600_power_level_*` functions are thin MMIO wrappers for DPM-related registers.
- `r600_start_dpm()` / `r600_stop_dpm()` implement a specific enable sequence, including SPLL bypass toggling and vblank waits.
- `r600_dpm_late_enable()` wires thermal IRQ support if an internal sensor is present.
- `r600_get_platform_caps()` and `r600_parse_extended_power_table()` parse AtomBIOS tables for platform caps, fan settings, clock/voltage dependency tables, phase shedding, CAC/PowerTune, UVD/VCE/SAMU/ACP tables, and PPM data.
- `r600_free_extended_power_table()` frees all dynamically allocated parsed-table storage.

Dependencies/integration:
- Depends on AtomBIOS layout definitions/macros (`atom.h`), Radeon PM state structures, DRM CRTC state, and many register macros from `r600d.h`.
- Populates runtime PM policy data consumed elsewhere in the driver; this file is mostly shared infrastructure and BIOS decoding rather than policy selection itself.

Risks:
- BIOS parsing is pointer/offset/version driven; correctness depends on strict table-size checks and the expected binary layout.
- Partial-allocation error paths are manual and complex, though `r600_free_extended_power_table()` centralizes final cleanup.
- Thermal range defaults in this area are aggressive, and `r600_dpm.h` explicitly questions them.
- Start/stop sequences are hardware-timing sensitive and use spin/poll waits rather than stronger completion signaling.

Study notes:
- The file naturally splits into two domains: register-level DPM primitives and AtomBIOS table ingestion.
- When tracing a field in `rdev->pm.dpm`, this file usually shows exactly where it comes from: MMIO programming or a specific BIOS subtable offset.
