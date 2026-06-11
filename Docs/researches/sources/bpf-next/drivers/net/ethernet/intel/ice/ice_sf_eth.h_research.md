# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_sf_eth.h

Source group: `group-002505-42d29453a316`
Grouped report: `Docs/researches/groups/group-002505-42d29453a316_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_sf_eth.h`
- Purpose: small interface header for Ethernet subfunction support.
- Important symbols/configuration:
  - `struct ice_sf_dev`: binds `auxiliary_device` to `ice_dynamic_port` and private devlink state.
  - `struct ice_sf_priv`: embeds `devlink_port` for the SF instance.
  - `ice_adev_to_sf_dev()` container helper.
  - Public lifecycle entry points: `ice_sf_driver_register`, `ice_sf_driver_unregister`, `ice_sf_eth_activate`, `ice_sf_eth_deactivate`.
- Dependencies:
  - Auxiliary bus and core ICE driver types from `ice.h`.
- Integration role:
  - Defines the minimal shared state needed between activation code and the auxiliary driver callbacks.
- Risks:
  - Ownership/lifetime is split between `ice_sf_dev`, `ice_sf_priv`, and `devlink`; the header does not encode those rules directly.
- Study notes:
  - `ice_sf_priv` is effectively the devlink-side anchor for an SF instance.
