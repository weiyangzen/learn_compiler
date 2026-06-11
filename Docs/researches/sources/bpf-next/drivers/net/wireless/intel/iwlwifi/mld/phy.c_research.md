# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/phy.c

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/phy.c`
- Purpose: manages PHY context identifiers/configuration, derives effective channel definitions from chanctx usage, and sends PHY context / PHY config commands to firmware.
- Important functions: `iwl_mld_allocate_fw_phy_id()` allocates from `mld->used_phy_ids`; `iwl_mld_get_chandef_from_chanctx()` chooses `ctx->def` vs `ctx->min_def` depending on active AP/FTM/FILS use; `iwl_mld_get_fw_ctrl_pos()` converts control-channel offset into firmware bit encoding.
- Firmware ABI role: `iwl_mld_phy_fw_action()` fills `iwl_phy_context_cmd` with channel/band/width/control-position/puncture data and optional AP sub-bandwidth; `iwl_mld_send_phy_cfg_cmd()` sends `PHY_CONFIGURATION_CMD` with chain masks and calibration triggers from firmware defaults.
- Dependencies: uses mac80211 chanctx iteration, PHY firmware API definitions from `fw/api/phy-ctxt.h`, and antenna-mask helpers from the wider MLD code.
- Risks/study notes: width translation defaults to 20 MHz after `WARN`; wrong width/control-position encoding would directly break firmware channel programming. `iwl_mld_update_phy_chandef()` immediately pushes a `MODIFY` action after changing cached chandef.
