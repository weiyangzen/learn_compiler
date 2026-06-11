# Research: sources/bpf-next/drivers/net/dsa/ocelot/felix.h

Source group: `group-002373-61ecee5b3fed`
Grouped report: `Docs/researches/groups/group-002373-61ecee5b3fed_research.md`

## `sources/bpf-next/drivers/net/dsa/ocelot/felix.h`
- Purpose: shared private definitions for the Felix DSA library and chip wrappers.
- Important symbols/configuration:
  - Port-mode bit definitions (`OCELOT_PORT_MODE_*`) are the validation vocabulary for DT `phy-mode`.
  - `struct felix_info` is the chip/platform descriptor: resources, regmaps, regfields, ops, VCAP geometry, PTP caps, quirks, and optional callbacks (`mdio_bus_alloc`, `port_setup_tc`, `configure_serdes`, `request_irq`, etc.).
  - `struct felix_tag_proto_ops` abstracts per-tagging-protocol setup/teardown, host-flood mask selection, and conduit migration.
  - `struct felix` owns the `dsa_switch`, embedded `struct ocelot`, optional internal MDIO/PCS objects, current tag protocol, xmit worker, and host-flood masks.
- Dependencies:
  - Assumes `struct ocelot`, DSA, regmap/reg_field, phylink PCS, and device-tree types from other headers.
- Integration role:
  - This is the ABI between `felix.c` and transport/chip drivers like `felix_vsc9959.c` and `ocelot_ext.c`.
- Risks:
  - Correct behavior depends strongly on `felix_info` completeness; missing resource names or callbacks change setup behavior materially.
  - `quirk_no_xtr_irq` enables a nontrivial alternate RX timestamp path, so chip descriptors must set it correctly.
- Study notes:
  - The design is data-driven: most chip variation is pushed into `felix_info` rather than scattered across `felix.c`.
