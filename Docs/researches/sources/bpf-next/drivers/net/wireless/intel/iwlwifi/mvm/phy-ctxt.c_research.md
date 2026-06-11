# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/phy-ctxt.c

Source group: `group-002817-c7f42fad7e6a`
Grouped report: `Docs/researches/groups/group-002817-c7f42fad7e6a_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/phy-ctxt.c`

Purpose: builds and applies PHY context commands, maps cfg80211 channel definitions into firmware channel/control-position encodings, and manages PHY context reference counting plus RLC configuration.

Important symbols/configuration:
- `iwl_mvm_get_channel_width()` converts `nl80211_chan_width` to firmware `IWL_PHY_CHANNEL_MODE*` values, including 320 MHz support.
- `iwl_mvm_get_ctrl_pos()` encodes control-channel offset relative to `center_freq1` into firmware bit layout.
- `iwl_mvm_phy_ctxt_cmd_data_v1()` and `iwl_mvm_phy_ctxt_cmd_data()` build old/new PHY context payloads; version choice is in `iwl_mvm_phy_ctxt_apply()`.
- `iwl_mvm_phy_ctxt_set_rxchain()` computes RX-chain info from static/dynamic chain counts and may force 2-chain diversity if `iwl_mvm_rx_diversity_allowed()`.
- `iwl_mvm_phy_send_rlc()` sends `RLC_CONFIG_CMD` only for supported command versions and only when not offloaded/disabled.
- `iwl_mvm_phy_ctxt_add()`, `changed()`, `ref()`, `unref()` manage lifecycle and state fields `channel`, `width`, `center_freq1`, `ref`.

Dependencies:
- Relies on firmware command versions for both `PHY_CONTEXT_CMD` and `RLC_CONFIG_CMD`.
- Uses helpers from `mvm.h` for channel-info packing, antenna masks, lmac selection, RX diversity, and capability gating.

Integration role:
- Used by MAC/link/channel-context code to create/update/remove firmware PHY contexts corresponding to mac80211 channel contexts.
- `iwl_mvm_phy_ctx_count()` inspects active interfaces to count bindings currently backed by PHY contexts.

Risks:
- PHY context ABI is version-sensitive; unsupported `PHY_CONTEXT_CMD` versions return `-EOPNOTSUPP`.
- Band changes under CDB support require remove-then-add semantics instead of modify; missing that would leave firmware state inconsistent.
- `iwl_mvm_phy_ctxt_unref()` removes with a synthesized 20 MHz chandef, so callers rely on firmware remove semantics rather than full previous configuration.

Study notes:
- The core path is `*_apply()` with a split between v1 and newer command formats.
- RLC is logically separate from PHY context creation and may be resent on unchanged channels when only chain configuration changes.
