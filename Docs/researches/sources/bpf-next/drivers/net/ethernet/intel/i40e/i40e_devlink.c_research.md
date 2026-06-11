# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_devlink.c

Source group: `group-002487-5231410be7ef`
Grouped report: `Docs/researches/groups/group-002487-5231410be7ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_devlink.c`
- Purpose: devlink integration for PF allocation/lifetime, info reporting, one runtime parameter, and physical port registration.
- Important symbols: parameter handlers `i40e_max_mac_per_vf_get/set`; devlink info helpers for DSN/FW/NVM/PBA strings; lifecycle/API functions `i40e_alloc_pf`, `i40e_free_pf`, `i40e_devlink_register/unregister`, `i40e_devlink_create_port/destroy_port`.
- Dependencies/integration: built on `net/devlink.h`, PCI DSN access, and existing firmware/NVM version helpers such as `i40e_info_nvm_ver`, `i40e_info_eetrack`, `i40e_info_civd_ver`. `i40e_alloc_pf` makes devlink own the `struct i40e_pf` storage.
- Risks/study notes: `max_mac_per_vf` is mutable only when SR-IOV is disabled, enforced in the setter. `i40e_devlink_register` logs parameter-registration failure but still calls `devlink_register`, so partial devlink functionality is possible.
