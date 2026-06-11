# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/smem.c

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/smem.c`
- Queries firmware for shared-memory layout and stores it into `fwrt->smem_cfg`. There are two parsers: legacy `iwl_parse_shared_mem()` for older layouts and `iwl_parse_shared_mem_22000()` for newer multi-LMAC notifications, with API-version checks for `rxfifo2_control_size`.
- Depends on firmware capability bits, command IDs (`SHARED_MEM_CFG` vs wide `SHARED_MEM_CFG_CMD`), `iwl_trans_send_cmd()`, and `iwl_rx_packet_payload_len()`. Risks/study points: parser choice is based on `device_family`, the 22000 path explicitly rejects too many advertised LMACs, and extended shared-memory fields are only valid when the FW capability is set.
