# Research: sources/bpf-next/drivers/gpu/drm/radeon/r600_dpm.h

Source group: `group-001784-686a516b6310`
Grouped report: `Docs/researches/groups/group-001784-686a516b6310_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/r600_dpm.h`
Purpose: shared DPM definitions for R600-family power management, including default constants, enum types, array sizes, thermal limits, and function declarations exported by `r600_dpm.c`.

Important symbols/configuration:
- Default/tuning constants such as `R600_ASI_DFLT`, `R600_BSP_DFLT`, `R600_VRC_DFLT`, `R600_SPLLSTEPTIME_DFLT`, and many per-threshold defaults.
- Table/count limits: `R600_PM_NUMBER_OF_TC`, `R600_PM_NUMBER_OF_SCLKS`, `R600_PM_NUMBER_OF_MCLKS`, `R600_PM_NUMBER_OF_VOLTAGE_LEVELS`, `R600_PM_NUMBER_OF_ACTIVITY_LEVELS`.
- Thermal bounds: `R600_TEMP_RANGE_MIN` and `R600_TEMP_RANGE_MAX`.
- Enums define core ABI-like state identifiers used throughout DPM code: `enum r600_power_level`, `enum r600_td`, `enum r600_display_watermark`, `enum r600_display_gap`.
- Extern declarations for `r600_utc[]`/`r600_dtc[]` and the full DPM helper API.

Dependencies/integration:
- Includes `radeon.h` and acts as the contract between generic Radeon PM code and R600-specific implementation.
- The constants here directly shape register programming and BIOS-derived policy interpretation in `r600_dpm.c`.

Risks:
- Many values are opaque “magic defaults”; changing them without hardware validation is risky.
- The inline comment on the temperature range suggests at least some policy constants were provisional rather than strongly validated.

Study notes:
- Treat this header as the vocabulary for the DPM subsystem: it defines the identifiers and default knobs that make the C file readable.
- Good companion for reviewing which values are hard-coded versus BIOS-derived.
