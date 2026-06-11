# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_drvinfo.h

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_drvinfo.h`
- Purpose: minimal declaration header for drvinfo/hwmon setup.
- Important symbols: `int aq_drvinfo_init(struct net_device *ndev);`
- Integration role: lets the main NIC setup code conditionally initialize hwmon exposure without pulling in implementation details.
- Study notes: intentionally tiny; all policy is in `aq_drvinfo.c`.
