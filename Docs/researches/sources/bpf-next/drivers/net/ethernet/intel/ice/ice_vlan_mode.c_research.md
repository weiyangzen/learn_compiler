# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vlan_mode.c

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vlan_mode.c`
- Purpose: detect, set, cache, and post-configure single VLAN mode (SVM) vs double VLAN mode (DVM/QinQ) at the device level.
- Important symbols: `ice_is_dvm_ena` reads cached state; `ice_set_vlan_mode` prefers DVM and falls back to SVM; `ice_post_pkg_dwnld_vlan_mode_cfg` caches the final mode after DDP download; helper tables `ice_dvm_dflt_recipes[]` rewrite default switch recipes for DVM.
- Dependencies: AQ commands for get/set VLAN mode, package metadata upload, recipe update helpers, port parameter configuration, boost TCAM setup, and device debug logging.
- Integration role: this is the mode-selection control plane that other VLAN code consults. It hides the firmware/DDP compatibility checks and the extra recipe mutations DVM requires.
- Risks: DVM support depends on both DDP and FW; failures silently fall back to SVM in `ice_set_vlan_mode`. Cached mode assumes runtime immutability after initialization. Recipe-update failures can block DVM even if detection succeeded.
- Study notes: follow the flow in three phases: capability check (`ice_is_dvm_supported`), mode programming (`ice_set_dvm`/`ice_set_svm`), then post-download cache/notification (`ice_post_pkg_dwnld_vlan_mode_cfg`).
