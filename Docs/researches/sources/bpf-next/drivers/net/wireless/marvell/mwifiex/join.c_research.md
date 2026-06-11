# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/join.c

Source group: `group-002828-6590b7c5efaf`
Grouped report: `Docs/researches/groups/group-002828-6590b7c5efaf_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/join.c`
- Purpose: builds and handles association and IBSS start/join commands, including security/auth TLVs, rates negotiation, band/channel TLVs, WMM/11n/11ac/11h appenders, and disconnect helpers.
- Important symbols/configuration: `mwifiex_cmd_802_11_associate()`, `mwifiex_ret_802_11_associate()`, `mwifiex_cmd_802_11_ad_hoc_start()`, `mwifiex_cmd_802_11_ad_hoc_join()`, `mwifiex_ret_802_11_ad_hoc()`, `mwifiex_associate()`, `mwifiex_deauthenticate()`, `mwifiex_band_to_radio_type()`, and `CAPINFO_MASK`.
- Dependencies: heavily uses `fw.h` command/TLV structs, state from `main.h`, and external helpers from WMM, 11n, 11ac, 11h, cfg80211, and command-send paths. `priv->wpa_ie`, `wps_ie`, `wapi_ie`, `gen_ie_buf`, and `attempted_bss_desc` are key shared state inputs.
- Integration role: this is the main translator from scanned BSS description/current security state into exact firmware association or ad-hoc commands. Response handlers then project firmware results back into driver state (`media_connected`, `curr_bss_params`, queue enablement, stored assoc response).
- Risks: command construction is pointer-arithmetic-heavy and does not visibly enforce a global output-buffer bound in this file. `mwifiex_setup_rates_from_bssdesc()` uses `strlen(out_rates)` on rate bytes, which relies on zero-terminated rate arrays rather than explicit lengths.
- Study notes: association flow supports host MLME, SAE PWE mode signaling from RSNX, and conditional 11n/11ac TLVs based on firmware capability and BSS flags. Disconnect behavior varies by mode: infra sends deauth, IBSS sends stop, AP sends UAP stop.
