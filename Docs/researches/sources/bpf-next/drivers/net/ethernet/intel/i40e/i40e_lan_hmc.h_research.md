# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_lan_hmc.h

Source group: `group-002488-2f0142133a45`
Grouped report: `Docs/researches/groups/group-002488-2f0142133a45_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_lan_hmc.h`

This header defines LAN HMC object shapes, resource types, sizes, and public APIs for queue-context manipulation and HMC lifecycle.

Important symbols and configuration:
- Queue context structs: `struct i40e_hmc_obj_rxq` and `struct i40e_hmc_obj_txq`. Many members are wider than the true hardware field width because packing in `i40e_lan_hmc.c` extracts only selected bits.
- Rx split modes: `enum i40e_hmc_obj_rx_hsplit_0`.
- Object sizes: `I40E_HMC_OBJ_SIZE_TXQ`, `I40E_HMC_OBJ_SIZE_RXQ`, `I40E_HMC_OBJ_SIZE_FCOE_CNTX`, `I40E_HMC_OBJ_SIZE_FCOE_FILT`.
- Resource typing: `enum i40e_hmc_lan_rsrc_type` and HMC layout model selection via `enum i40e_hmc_model`.
- Create/delete request structs: `i40e_hmc_lan_create_obj_info`, `i40e_hmc_lan_delete_obj_info`.
- Public API: `i40e_init_lan_hmc`, `i40e_configure_lan_hmc`, `i40e_shutdown_lan_hmc`, and the Tx/Rx queue context clear/set functions.

Dependencies and integration role:
- Includes `i40e_hmc.h` and provides the LAN-specific schema consumed by `i40e_lan_hmc.c` and other queue-management code.

Risks and study notes:
- The apparent field sizes in the structs are not the hardware ABI; the true ABI is the offset/width tables in `i40e_lan_hmc.c`.
- `prefena` in `struct i40e_hmc_obj_rxq` is explicitly noted as normally needing to be set during initialization, which makes it a useful field to track when studying RX queue bring-up.
