# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_devlink.h

Source group: `group-002467-95c7af53a447`
Grouped report: `Docs/researches/groups/group-002467-95c7af53a447_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_devlink.h`
Purpose: tiny VF devlink header carrying the private wrapper and init/uninit prototypes.

Important symbols/configuration: `struct hclgevf_devlink_priv`, `hclgevf_devlink_init`, `hclgevf_devlink_uninit`.

Dependencies: `hclgevf_main.h` for `struct hclgevf_dev`.

Integration role: provides the only visible interface for VF devlink lifecycle management in this subset.

Risks: trivial itself; correctness depends on callers pairing init/uninit and on `hdev->devlink` ownership discipline.

Study notes: the private struct is intentionally minimal, just enough for `devlink_priv()` to recover `hdev`.
