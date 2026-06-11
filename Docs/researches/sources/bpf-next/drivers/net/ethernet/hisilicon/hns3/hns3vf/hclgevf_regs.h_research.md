# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_regs.h

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_regs.h`
- Small public header exporting VF register-dump helpers for callers using `struct hnae3_handle`.
- Important symbols are just `hclgevf_get_regs_len()` and `hclgevf_get_regs()`.
- Dependency/integration role is minimal: it separates the ethtool-facing dump implementation from the rest of the VF driver.
- Risk is negligible; the real contract is that callers must provide a valid initialized handle and adequately sized output buffer.
