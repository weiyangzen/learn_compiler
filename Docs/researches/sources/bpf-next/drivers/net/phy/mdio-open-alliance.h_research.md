# Research: sources/bpf-next/drivers/net/phy/mdio-open-alliance.h

Source group: `group-002695-f903ce3afc91`
Grouped report: `Docs/researches/groups/group-002695-f903ce3afc91_research.md`

## `sources/bpf-next/drivers/net/phy/mdio-open-alliance.h`
- Purpose: header defining OPEN Alliance TC14 MDIO register addresses and bitfields for PLCA and advanced 10BASE-T1S diagnostics.
- Important symbols/config: PLCA register block (`MDIO_OATC14_PLCA_*`), field masks such as `MDIO_OATC14_PLCA_EN`, node count/ID fields, advanced diagnostic registers (`MDIO_OATC14_ADFCAP`, `MDIO_OATC14_HDD`, `MDIO_OATC14_DCQ_SQI`, `MDIO_OATC14_DCQ_SQIPLUS`), `OATC14_SQI_MAX_LEVEL`, and `enum oatc14_hdd_status`.
- Dependencies: includes `<linux/mdio.h>` for generic MDIO constants and `BIT`/`GENMASK` use. Assumes all OATC14 registers live in `MDIO_MMD_VEND2`.
- Integration role: pure ABI/header surface for PHY drivers implementing OPEN Alliance PLCA or diagnostics. No code, but register naming standardizes later driver logic and ethtool/netlink exposure.
- Risks: comments reference an external spec version/date, but this header hardcodes register meanings; if specs evolve, consumers must reconcile against these definitions.
- Study notes: useful as a map from standard terminology to bit-level MDIO encoding. The `enum oatc14_hdd_status` is the clearest semantic summary for harness-defect results.
