# Research: sources/bpf-next/include/linux/fsl/enetc_mdio.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsl/enetc_mdio.h`
Purpose: ENETC MDIO/PCS register definitions and optional MDIO access API.
Key symbols/config: PCS register offsets/bitfields, `enum enetc_pcs_speed`, `struct enetc_mdio_priv`, and `enetc_mdio_read/write_c22/c45()` plus `enetc_hw_alloc()` gated by `CONFIG_FSL_ENETC_MDIO`.
Dependencies/integration: PHY/MDIO subsystem plus ENETC hardware abstraction.
Risks/study notes: 2.5G SGMII intentionally aliases the 1G speed encoding because of SerDes PLL assumptions; that comment is important for debugging link mode setup. Stubbed-out builds return `-EINVAL`/`ERR_PTR(-EINVAL)`.
