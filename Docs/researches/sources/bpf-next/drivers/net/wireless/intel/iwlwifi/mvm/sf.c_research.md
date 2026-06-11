# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/sf.c

Source group: `group-002819-a89c4dc15770`
Grouped report: `Docs/researches/groups/group-002819-a89c4dc15770_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/sf.c`
- Purpose: Smart FIFO state management. It computes whether SF should be uninitialized, init-off, or full-on based on active interfaces and associated station capabilities, then sends `REPLY_SF_CFG_CMD`.
- Important symbols:
  - `iwl_mvm_sf_update()` is the policy entrypoint. It counts active non-P2P bound interfaces, optionally ignores/removes one VIF, and chooses `SF_INIT_OFF`, `SF_FULL_ON`, or `SF_UNINIT`.
  - `iwl_mvm_bound_iface_iterator()` performs the active-interface census and records the station/AP STA pointer when relevant.
  - `iwl_mvm_fill_sf_command()` populates watermarks and timeout tables. For associated stations it inspects all `sta->link[]` entries and chooses watermark based on maximum RX NSS and whether the peer is legacy/HT/VHT/HE/EHT capable.
  - `iwl_mvm_sf_config()` validates state transitions, fills the command, sends it asynchronously, and updates `mvm->sf_state`.
- Dependencies/configuration:
  - Depends on `mac80211` VIF/STA/link-sta objects and multi-link station capability fields (`ht_cap`, `vht_cap`, `he_cap`, `eht_cap`, `rx_nss`).
  - Uses firmware API gating: if `IWL_UCODE_TLV_API_SMART_FIFO_OFFLOAD` exists, software SF updates are skipped.
  - Static timeout tables `sf_full_timeout_def` and `sf_full_timeout` encode the runtime policy.
- Integration role: small policy layer connecting interface topology and peer PHY capability to the firmware’s Smart FIFO tuning command.
- Risks:
  - State selection is coarse and topology-dependent; multi-interface edge cases rely on correct active-interface counting.
  - `SF_FULL_ON` requires a valid station pointer; incorrect association timing would make the update fail.
  - Multi-link capability collapse into a single max-NSS watermark is simple but easy to misread during debugging.
- Study notes:
  - The main thing to trace is `iwl_mvm_sf_update()`; the rest is command materialization.
  - The file is self-contained compared with `rxmq.c` and `scan.c`, so it is a good entry point for understanding smaller `mvm` policy modules.
