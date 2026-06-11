# Research: sources/bpf-next/include/drm/display/drm_scdc.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/display/drm_scdc.h`
- Purpose: register map and bit definitions for HDMI 2.x Status and Control Data Channel (SCDC).
- Important symbols: offsets for sink/source version, update flags, TMDS config, scrambler status, status/error detection, test config, and manufacturer/device identification fields.
- Dependencies/integration: standalone protocol constant header, typically used over DDC/I2C by HDMI helpers or bridge drivers.
- Risks: this is wire-protocol ABI. Scrambling and high-TMDS clock ratio bits must be programmed consistently on source and sink. Error counters use validity bits that callers must check.
- Study notes: the core operational registers are `SCDC_TMDS_CONFIG`, `SCDC_SCRAMBLER_STATUS`, and update/status flags; the rest is mainly diagnostics/identification.
