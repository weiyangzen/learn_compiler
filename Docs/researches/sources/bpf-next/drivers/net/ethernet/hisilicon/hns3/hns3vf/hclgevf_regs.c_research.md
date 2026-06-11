# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_regs.c

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_regs.c`
- Provides ethtool-style register dump support for the VF by packaging register values into a small TLV stream with a fixed header and tag classes for CMDQ, common registers, per-ring registers, and per-interrupt registers.
- Important symbols are the static register address lists, TLV/header structs, `hclgevf_get_regs_len()`, and `hclgevf_get_regs()`; dump version is the firmware version from `hdev->fw_version`.
- Dependencies are register definitions from `hclgevf_main.h`/`hclgevf_regs.h` and queue IO bases from initialized TQPs; integration role is diagnostics/observability rather than runtime control.
- Risks are mostly sizing/consistency issues: dump length depends on `num_tqps` and `num_msi_used`, and the code assumes queue/vector state is already initialized and stable while reading.
