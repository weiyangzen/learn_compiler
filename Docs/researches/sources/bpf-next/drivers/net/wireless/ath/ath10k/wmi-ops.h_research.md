# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/wmi-ops.h

Source group: `group-002726-7ed5ac8dc1cf`
Grouped report: `Docs/researches/groups/group-002726-7ed5ac8dc1cf_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/wmi-ops.h`
- Purpose: declares the generic WMI operations interface and provides the inline wrapper layer that higher-level ath10k code calls for WMI event parsing and command generation/sending.
- Important symbols: `struct wmi_ops` is the central vtable, split into RX/parser callbacks (`rx`, `pull_*`, `map_svc*`) and command builders (`gen_*`, plus `cleanup_mgmt_tx_send`). The inline helpers typically check for op presence, call the generator/parser, then route through `ath10k_wmi_cmd_send()` using `ar->wmi.cmd->...cmdid`.
- Integration role: this header is the contract between firmware-format-specific backends such as TLV and the rest of ath10k. It hides per-firmware differences behind one stable call surface for scan/vdev/peer/power/WoW/TDLS/stats/gpio/spectral features.
- Dependencies: relies on many WMI argument structs, `struct ath10k`, `struct sk_buff`, and a populated `ar->wmi` containing both an ops table and a command-ID map. Several wrappers also touch mac80211 objects directly, e.g. `ath10k_wmi_mgmt_tx()`.
- Risks: wrapper coverage is not fully uniform. `ath10k_wmi_gpio_output()` checks `gen_gpio_config` instead of `gen_gpio_output`, which can falsely return `-EOPNOTSUPP`; `ath10k_wmi_vdev_wmm_conf()` lacks the usual null-op guard; `ath10k_wmi_mgmt_tx()` marks ACK success immediately because the interface lacks a real ACK event, so semantics are intentionally approximate.
- Study notes: read this as the “public API” for WMI. When analyzing a backend, map each populated `wmi_ops` slot back to these wrappers and to the `ar->wmi.cmd` command-ID fields they consume.
