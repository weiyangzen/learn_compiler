# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_mdio.h

Source group: `group-002467-95c7af53a447`
Grouped report: `Docs/researches/groups/group-002467-95c7af53a447_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_mdio.h`
Purpose: thin public header for PF-side MDIO/PHY routines.

Important symbols/configuration: prototypes for MDIO bus setup, PHY connect/disconnect/start/stop, and raw PHY register access.

Dependencies: `hnae3.h` for `struct hnae3_handle`; forward-declares `struct hclge_dev`.

Integration role: lets other PF modules call MDIO/PHY lifecycle helpers without exposing the private command struct details from `hclge_mdio.c`.

Risks: minimal by itself; API stability matters because these functions encode the only visible PHY-management entry points in this subset.

Study notes: pair directly with `hclge_mdio.c`; there is no additional policy here.
