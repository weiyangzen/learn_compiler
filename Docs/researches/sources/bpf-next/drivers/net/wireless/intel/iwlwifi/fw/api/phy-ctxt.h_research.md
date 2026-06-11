# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/phy-ctxt.h

Source group: `group-002805-13f50682cd15`
Grouped report: `Docs/researches/groups/group-002805-13f50682cd15_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/phy-ctxt.h`
Defines PHY-context configuration ABI: band/channel/width/control-channel encoding and per-context programming structs.

- Purpose: models firmware PHY contexts, including channel geometry, RX-chain control, and later SBB/puncturing fields for wider-band EHT operation.
- Important symbols: band and width macros (`PHY_BAND_*`, `IWL_PHY_CHANNEL_MODE*`), control-position encoding macros, `iwl_fw_channel_info_v1` and current `iwl_fw_channel_info`, `iwl_phy_context_cmd_tail`, `iwl_phy_context_cmd_v1`, and current `iwl_phy_context_cmd`.
- Dependencies: uses little-endian types only; comments reference `enum iwl_ctxt_action` from elsewhere but do not define it here.
- Integration role: driver uses these structs to create/modify PHY contexts tied to bindings/LMACs before MAC/link contexts can operate on a channel. The newer command supports sideband bandwidth and puncture masks for wide-channel operation.
- Risks/study notes: several fields are underdocumented (`txchain_info`, `acquisition_data`, `rxchain_info` comment is `???`). The current struct reuses a union across versions, so parsing must follow firmware API version. Control-channel position encoding is nontrivial and important for 80/160/320 MHz correctness.
