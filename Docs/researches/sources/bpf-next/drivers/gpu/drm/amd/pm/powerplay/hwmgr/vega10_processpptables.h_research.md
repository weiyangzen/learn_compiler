# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_processpptables.h

Source group: `group-001589-50cdaaf19ff7`
Grouped report: `Docs/researches/groups/group-001589-50cdaaf19ff7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_processpptables.h`
- Purpose: small companion header for PPTable parsing support.
- Important symbols/configuration: `enum Vega10_I2CLineID` defines firmware-encoded I2C line IDs; `Vega10_I2C_*` macros map them to concrete SCL/SDA identifiers; exports `vega10_pptable_funcs`, table-entry accessors, and `vega10_baco_set_cap()`.
- Integration role: shared definitions used by `vega10_processpptables.c`, especially for translating PPTable power-tune I2C line fields into runtime line numbers.
- Dependencies: includes `hwmgr.h` for `pp_hwmgr`, `pp_power_state`, and `pp_table_func`.
- Risks: this header is part of the firmware-decoding boundary; wrong line constants would silently misroute thermal/VR/PLX I2C wiring metadata.
- Study notes: the I2C line constants are not generic Linux I2C IDs; they are Vega10-specific firmware encodings and runtime aliases.
