# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sta_cmd.c

Source group: `group-002830-b0bacd413b73`
Grouped report: `Docs/researches/groups/group-002830-b0bacd413b73_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sta_cmd.c`
- **Purpose:** Builds firmware command payloads for station-mode/core operations and provides the main dispatch function `mwifiex_sta_prepare_cmd()`. It also defines the station initialization sequence in `mwifiex_sta_init_cmd()`.
- **Important symbols/configuration:** Module params `drcs` and `disable_auto_ds`; many command builders for RSSI, MAC control, SNMP MIB, rate/power config, host sleep, key material v1/v2, register/memory access, TDLS, coalescing, robust coexistence, GTK rekey offload, channel-region config, and SDIO RX aggregation config. `mwifiex_sta_prepare_cmd()` is the central switch; `mwifiex_sta_init_cmd()` sequences first-interface setup.
- **Dependencies:** Depends on host command structure definitions/macros from included mwifiex headers and on `mwifiex_send_cmd()` to submit prepared commands. Visible cross-bus coupling includes SDIO-only `HostCmd_CMD_SDIO_SP_RX_AGGR_CFG`, PCIe-only host descriptor setup, device-tree calibration download, and firmware capability checks (`ISSUPP_*`).
- **Integration role:** This is the protocol encoder between higher-level driver state and firmware ABI. It converts driver structs/user intent into exact command/TLV layouts, and the init path enables transport features that `sdio.c` later relies on. Notable cross-file path: `mwifiex_sta_init_cmd()` may enable SDIO single-port RX aggregation, which `sta_cmdresp.c` confirms and `sdio.c` uses during RX deaggregation.
- **Risks:** Heavy use of variable-length TLVs and manual size arithmetic; small mistakes here break the firmware ABI silently. `data_buf` is type-switched by command number, so misuse is easy. Version branching (`fw_api_ver`, `key_api_major_ver`) changes payload format materially. Parsers for calibration / rgpower hostcmd text are permissive and syntax-sensitive.
- **Study notes:** Read `mwifiex_sta_prepare_cmd()` as the index, then inspect only the builders for commands you care about. `mwifiex_sta_init_cmd()` is a useful summary of what firmware features the driver expects to establish early.
