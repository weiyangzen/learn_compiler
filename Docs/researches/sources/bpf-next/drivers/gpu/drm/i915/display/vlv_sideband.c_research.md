# Research: sources/bpf-next/drivers/gpu/drm/i915/display/vlv_sideband.c

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/vlv_sideband.c`
Purpose: thin adapter from logical DPIO PHY identifiers to IOSF sideband units, plus DPIO read/write helpers. Important symbols are `vlv_dpio_phy_to_unit()`, `vlv_dpio_read()`, and `vlv_dpio_write()`, depending on `intel_dpio_phy.h` and the lower-level IOSF sideband layer. Integration role is to hide Cherryview vs Valleyview PHY-to-unit routing from higher display code; visible risk is that the all-ones read warning is heuristic and may false-positive for valid registers.
