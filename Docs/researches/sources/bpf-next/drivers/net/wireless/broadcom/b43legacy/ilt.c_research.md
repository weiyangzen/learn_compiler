# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/ilt.c

Source group: `group-002781-d3a530675995`
Grouped report: `Docs/researches/groups/group-002781-d3a530675995_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/ilt.c`
Purpose: stores predefined internal lookup table data and provides PHY ILT access helpers.  
Important symbols/configuration: large constant tables for rotor/retard, fine frequency, noise, noise scale, and sigma-squared values; helpers `b43legacy_ilt_write()`, `b43legacy_ilt_write32()`, and `b43legacy_ilt_read()` access PHY ILT control/data registers.  
Dependencies/integration: depends on PHY register definitions from `b43legacy.h`/`phy.h`; these tables are calibration/input data for PHY setup paths elsewhere.  
Risks/study notes: content is pure hardware tuning data, so correctness is about exact values and offsets rather than control flow; any consumer writing wrong widths or offsets would silently miscalibrate the PHY.
