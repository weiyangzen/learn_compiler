# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns_mdio.c

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns_mdio.c`
- Platform MDIO bus driver for Hisilicon hardware, supporting Clause 22 and Clause 45 transactions plus bus reset through either DT/syscon registers or ACPI `_RST`.
- Important symbols are `hns_mdio_read_c22/c45()`, `hns_mdio_write_c22/c45()`, `hns_mdio_wait_ready()`, `hns_mdio_reset()`, and `hns_mdio_probe()`; register field macros encode PHY/device addresses, opcodes, and readiness polling.
- Dependencies include Linux MDIO/phylib/platform/of/acpi/regmap APIs; integration role is generic bus provisioning so PHY consumers can attach through DT or ACPI-described MDIO topology.
- Risks are long busy-wait loops (`MDIO_TIMEOUT`), reset path dependence on optional syscon/ACPI metadata, and sparse validation around device-tree phandle arguments; probe falls back differently for OF vs ACPI.
- Study note: transaction flow is straightforward: wait-ready, optionally write target register address, issue command, wait-ready again, then read status/data.
