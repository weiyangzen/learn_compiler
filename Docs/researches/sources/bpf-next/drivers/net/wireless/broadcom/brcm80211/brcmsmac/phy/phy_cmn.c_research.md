# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_cmn.c

Source group: `group-002790-aab9ff428055`
Grouped report: `Docs/researches/groups/group-002790-aab9ff428055_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_cmn.c`
- Purpose: common PHY control layer for `brcmsmac`, shared by NPHY and LCNPHY. It owns attach/detach, PHY/radio register access, channel/frequency lookup, watchdog/calibration scheduling, antenna/radio state changes, noise sampling, and generic tx-power target calculation.
- Important symbols/configuration: `VALID_*_RADIO` gates supported radio IDs; `chan_info_all[]` and `ofdm_rate_lookup[]` are the visible static lookup tables; `PHY_WREG_LIMIT` throttles write posting on PCI; `wlc_phy_attach`, `wlc_phy_init`, `wlc_phy_watchdog`, `wlc_phy_txpower_recalc_target`, `wlc_phy_noise_sample_request`, and `wlc_phy_cal_perical` are the main orchestration entry points.
- Dependencies: heavily tied to BCMA/D11 register access (`bcma_*`, `D11REGOFFS`), firmware/shared-memory shim calls (`wlapi_*`), chanspec macros, and backend-specific hooks via `pi->pi_fptr` plus helpers like `wlc_phy_attach_nphy`, `wlc_phy_attach_lcnphy`, `wlc_phy_switch_radio_nphy`, `wlc_lcnphy_*`.
- Integration role: this is the bridge between higher MAC/shim code and per-PHY implementations. It creates `struct brcms_phy`, populates public state in `pubpi_ro`, selects the backend, updates ucode SHM, and centralizes logic that should behave the same across PHY families.
- Risks: many hardcoded register addresses and corerev/rev-specific branches make behavior fragile. `wlc_phy_init()` has early `return` paths after setting `init_in_progress = true`, so error paths can leave init permanently wedged. `wlc_phy_detach()` computes `container_of` before checking `pih`, so a null caller would be unsafe. `wlc_phy_txpower_set()` ignores its `override` argument and forces `txpwroverride = false`.
- Study notes: start with `wlc_phy_attach()` to understand object lifetime and backend selection, then trace `wlc_phy_init()` and `wlc_phy_watchdog()` for runtime behavior. The tx-power path is `*_limit_set`/`*_set` -> `wlc_phy_txpower_recalc_target()` -> backend `txpwrrecalc`/SHM update.
