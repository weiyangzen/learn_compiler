# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_nvm.c

Source group: `group-002502-f5e986020de4`
Grouped report: `Docs/researches/groups/group-002502-f5e986020de4_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_nvm.c`
- Purpose: implements ICE flash/NVM access, Shadow RAM reads, flash bank discovery, version extraction, checksum/activation commands, and PLDM-style firmware update adminq helpers.
- Important symbols: `ice_aq_read_nvm`, `ice_read_flat_nvm`, `ice_aq_update_nvm`, `ice_aq_erase_nvm`, `ice_acquire_nvm`/`ice_release_nvm`, `ice_determine_active_flash_banks`, `ice_init_nvm`, `ice_nvm_validate_checksum`, `ice_nvm_write_activate`, `ice_nvm_set_pkg_data`, `ice_nvm_pass_component_tbl`.
- Dependencies/configuration: relies on AdminQ descriptor helpers from `ice_common.h`, MMIO register reads via `rd32(GLNVM_*)`, cached state in `hw->flash`, Linux allocators (`vzalloc`, `kcalloc`), endian helpers, and resource locking through `ice_acquire_res`/`ice_release_res`.
- Integration role: this is the NVM control plane for device bring-up and update flows. `ice_init_nvm` populates flash geometry, active/inactive bank metadata, CSS header lengths, and active-bank version info used by the rest of the driver.
- Risks: many routines depend on exact firmware layout/bit encodings; `ice_read_flat_nvm` can partially fill the caller buffer before failing; `ice_init_nvm` logs but ignores active OROM/netlist read failures and still returns success; CIVD scanning assumes 512-byte alignment and checksum semantics; blank-NVM mode is explicitly unsupported and hard-fails.
- Study notes: Shadow RAM reads are constrained both by `ICE_AQ_MAX_BUF_LEN` and sector boundaries; bank selection is derived from Shadow RAM control bits plus pointer/size words; PFA TLV walking is guarded with `check_add_overflow`; inactive-bank version helpers are thin wrappers over the same banked readers.
