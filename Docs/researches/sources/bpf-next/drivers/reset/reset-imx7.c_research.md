# Research: sources/bpf-next/drivers/reset/reset-imx7.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-imx7.c`
Purpose: SRC-backed reset controller for i.MX7, i.MX8MQ, and i.MX8MP families with per-variant signal tables and custom polarity/timing rules.

Important symbols/configuration: `struct imx7_src_signal` tables map every reset ID to `offset` and `bit`; per-variant `struct imx7_src_variant` carries the table and ops; `*_reset_set()` handles special cases like active-low enable bits and PCIe PHY release delays before register writes.

Dependencies/integration: Uses a syscon regmap attached to the current device node; one platform driver selects variant data from `of_match_table`.

Risks/study notes: Several resets are not simple “assert bit / clear bit” lines: some IDs invert logical meaning (`APPS_EN`, many MIPI DSI resets, `M4_ENABLE`, `PCIEPHY_PERST` on 8MP) and some require pre-deassert delay. The large variant tables are effectively the ABI surface.
