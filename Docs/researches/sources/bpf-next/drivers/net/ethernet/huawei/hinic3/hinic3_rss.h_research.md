# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_rss.h

Source group: `group-002472-c92a075e2d22`
Grouped report: `Docs/researches/groups/group-002472-c92a075e2d22_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_rss.h`
- **Purpose:** Small public RSS control surface.
- **Important symbols/config:** `hinic3_rss_init`, `hinic3_rss_uninit`, `hinic3_try_to_enable_rss`, `hinic3_clear_rss_config`.
- **Dependencies/integration:** Called by broader NIC open/close or capability-probing paths.
- **Risks/study notes:** No state lives here; semantics depend entirely on `struct hinic3_nic_dev`.
