# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/stats.h

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/stats.h`
- Purpose: public prototypes for periodic stats control, station statistics export, firmware stats handlers, and FW-side stats clearing.
- Integration role: connects generic MLD code to statistics-driven behavior without exposing internal helper details.
- Study notes: minimal header; the real data coupling is via `mld->scan.traffic_load` in `scan.h`.
