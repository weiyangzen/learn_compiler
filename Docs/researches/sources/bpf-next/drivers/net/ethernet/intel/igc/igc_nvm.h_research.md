# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_nvm.h

Source group: `group-002517-784e8a5412df`
Grouped report: `Docs/researches/groups/group-002517-784e8a5412df_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_nvm.h`

- Purpose: public header for the NVM helper surface used elsewhere in the driver.
- Exported API:
  - `igc_read_mac_addr`
  - `igc_read_nvm_eerd`
  - `igc_validate_nvm_checksum`
  - `igc_update_nvm_checksum`
- Dependencies/configuration:
  - Relies on `struct igc_hw` and integer typedefs being visible from prior includes; this header itself is minimal and carries no local includes.
- Integration role:
  - Defines the NVM-facing contract used by MAC/probe code and hardware-op tables.
- Risks:
  - No inline documentation beyond prototypes; semantic details live in `igc_nvm.c` and call sites.
  - The header does not declare polling helpers, keeping them private to the translation unit.
- Study notes:
  - This is a narrow interface header; the meaningful behavior is entirely in `igc_nvm.c`.
