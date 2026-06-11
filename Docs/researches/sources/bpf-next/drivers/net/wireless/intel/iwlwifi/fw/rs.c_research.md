# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/rs.c

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/rs.c`
- Implements small exported rate-formatting utilities for firmware rate values: `iwl_fw_rate_idx_to_plcp()`, `iwl_rate_mcs()`, `iwl_rs_pretty_ant()`, `iwl_rs_pretty_bw()`, `rs_pretty_print_rate()`, and `iwl_he_is_sgi()`. Static tables map legacy firmware indices to PLCP codes, Mbps strings, MCS text, antenna names, and bandwidth labels.
- This is formatting/diagnostic glue used by higher layers and debug paths rather than control logic. Risks/study points: array lookups assume valid caller indices except for antenna/BW prettifiers, `rate_mcs` has one more entry than `fw_rate_idx_to_plcp`, and HE SGI detection is deliberately narrow to SU/EXT_SU + exact GI/LTF combination.
