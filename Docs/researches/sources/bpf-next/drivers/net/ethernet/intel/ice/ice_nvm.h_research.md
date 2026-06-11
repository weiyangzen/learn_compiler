# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_nvm.h

Source group: `group-002502-f5e986020de4`
Grouped report: `Docs/researches/groups/group-002502-f5e986020de4_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_nvm.h`
- Purpose: public NVM interface for the ICE driver subset, exposing read/update/activation/version APIs and the Option ROM CIVD layout.
- Important symbols: packed `struct ice_orom_civd_info` and prototypes for `ice_init_nvm`, Shadow RAM/NVM accessors, version getters, checksum/activation helpers, and PLDM package/component update commands.
- Dependencies/configuration: depends on core driver types such as `struct ice_hw`, `struct ice_sq_cd`, `struct ice_nvm_info`, `struct ice_orom_info`, and `struct ice_netlist_info` from shared headers.
- Integration role: this header is the contract layer between NVM implementation and the rest of the driver; it keeps firmware-update and flash-inspection entry points centralized.
- Risks: ABI-sensitive struct packing matters for `ice_orom_civd_info`; callers must understand locking/ownership expectations because the header exposes both low-level AQ commands and higher-level helpers.
- Study notes: exported surface is broad, but only a few calls are likely common on hot paths: `ice_init_nvm`, `ice_read_sr_word`, checksum validation, and inactive-bank version queries.
