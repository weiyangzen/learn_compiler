# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_rss.c

Source group: `group-002472-c92a075e2d22`
Grouped report: `Docs/researches/groups/group-002472-c92a075e2d22_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_rss.c`
- **Purpose:** RSS capability setup, default key/indirection allocation, and hardware programming.
- **Important symbols/config:** `hinic3_rss_cfg()`, `hinic3_set_rss_type()`, `hinic3_rss_cfg_hash_type()`, `hinic3_rss_cfg_hash_key()`, `hinic3_try_to_enable_rss()`. Default hash type is XOR and default flow types enable IPv4/IPv6 TCP/UDP.
- **Dependencies/integration:** Uses mailbox and command-queue management messages (`hinic3_send_mbox_to_mgmt`, `hinic3_cmdq_direct_resp`) and ethtool helpers for default indirection table generation. Updates `nic_dev->q_params.num_qps`.
- **Risks/study notes:** RSS enablement mutates queue-count selection; failures fall back to single-queue mode. `hinic3_set_hw_rss_parameters(..., 0)` programs RSS tables before later enabling RSS, so bring-up order matters.
