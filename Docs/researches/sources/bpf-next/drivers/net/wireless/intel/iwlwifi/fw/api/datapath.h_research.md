# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/datapath.h

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/datapath.h`
Defines the newer datapath-group command ABI: DQA, MU groups, time-sync/PTM, channel estimation capture, RLC/SAD config, BAID allocation, scheduler queue config, security keys, thermal dual-chain requests, and a few notifications. Important payloads include `iwl_channel_estimation_cfg`, `iwl_rlc_config_cmd`, `iwl_rx_baid_cfg_cmd`, `iwl_scd_queue_cfg_cmd`, and `iwl_sec_key_cmd`. Integration role is modern datapath control and offload setup; risks are complex unions/versioning, dense bitfields, and the fact that several structures carry raw key material or queue memory addresses.
