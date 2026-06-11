# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sta_cmdresp.c

Source group: `group-002830-b0bacd413b73`
Grouped report: `Docs/researches/groups/group-002830-b0bacd413b73_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sta_cmdresp.c`
- **Purpose:** Decodes firmware command responses, updates driver state, and handles response errors. `mwifiex_process_sta_cmdresp()` is the main dispatch point paired with `mwifiex_sta_prepare_cmd()`.
- **Important symbols/configuration:** `mwifiex_process_cmdresp_error()` centralizes failure handling; response handlers cover rate/power, MAC address, scan, power save, key material, 11d/regdomain, TDLS, SDIO RX aggregation config, packet aggregation control, and channel info. `mwifiex_create_custom_regdomain()` turns FW channel TLVs into cfg80211 reg rules.
- **Dependencies:** Consumes the same host command structs/TLV layouts prepared in `sta_cmd.c`, mutates `mwifiex_private` / `mwifiex_adapter` state used by the rest of the driver, and calls outward into cfg80211 and other mwifiex subsystems (`mwifiex_cancel_scan`, BA/WMM helpers, wakeup-reason handling).
- **Integration role:** This is the protocol decoder half of station command handling. It closes the loop for init/config commands, propagates transport-specific negotiated values back into the adapter, and feeds cfg80211-facing state such as MAC address, disconnect state, and regulatory domain data.
- **Risks:** TLV walking in rate/regdomain handlers is manual. `mwifiex_ret_reg_access()` uses `r.bbp->value` in the RF-register case even though `r.rf` was selected; the union layout likely masks it, but it is fragile and confusing. `mwifiex_ret_ver_ext()` contains a hard-coded firmware version string special case that affects deep sleep behavior and is easy to overlook in debugging.
- **Study notes:** Pair this file with `sta_cmd.c` command-for-command. For SDIO-specific behavior, focus on `mwifiex_ret_sdio_rx_aggr_cfg()` and `HostCmd_CMD_RECONFIGURE_TX_BUFF`, since they update fields later consumed by `sdio.c`.
