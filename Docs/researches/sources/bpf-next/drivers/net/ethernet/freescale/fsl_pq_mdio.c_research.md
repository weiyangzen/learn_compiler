# Research: sources/bpf-next/drivers/net/ethernet/freescale/fsl_pq_mdio.c

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fsl_pq_mdio.c`
Purpose: generic Freescale PowerQUICC MDIO/MIIM bus driver shared across gianfar, eTSEC2, UCC, and FMan DT nodes. Important symbols: wire-format register structs `fsl_pq_mii`/`fsl_pq_mdio`, bus ops `fsl_pq_mdio_read()` / `write()` / `reset()`, per-compatible data `fsl_pq_mdio_data`, TBIPA setup helper `set_tbipa()`, and `fsl_pq_mdio_probe()`. Dependencies/integration: selected by OF compatible data; optional hooks derive TBIPA register location or configure QE/UCC MII master muxing; registered bus is created with `of_mdiobus_register()`. Risks/study notes: probe manually `kfree(new_bus)` on error even though the bus came from `mdiobus_alloc_size()`, TBIPA handling mixes direct iomap and computed in-map addresses, and UCC configuration scans the whole DT by physical range, so it is sensitive to DT correctness.
