# Research: sources/bpf-next/drivers/net/dsa/microchip/ksz_common.h

Source group: `group-002368-79217ac5eda6`
Grouped report: `Docs/researches/groups/group-002368-79217ac5eda6_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/ksz_common.h`
Shared internal header defining the driver’s core data model, register abstractions, helper macros, inline regmap accessors, and the `ksz_dev_ops` interface consumed by `ksz_common.c` and bus/chip backends.

Important symbols/configuration:
- `struct ksz_chip_data`: per-variant static metadata, including capabilities, port properties, register tables, and regmap access filters.
- `struct ksz_device`: main runtime object holding DSA switch, regmaps, locks, IRQ/PTP state, port array, PHY mapping, WoL/HSR state, and bus-private data.
- `struct ksz_port`, `struct ksz_port_mib`, `struct ksz_irq`, `struct ksz_switch_macaddr`: per-port stats/IRQ/PTP/MAC-sharing state.
- `struct ksz_dev_ops`: family backend contract for PHY/MIB/VLAN/FDB/MDB/mirror/MTU/PME/PTP/PCS/setup/reset/init hooks.
- Enums `ksz_model`, `ksz_regs`, `ksz_masks`, `ksz_shifts`, `ksz_xmii_ctrl0/1`: index spaces for the table-driven register abstraction.
- Inline accessors `ksz_read8/16/32`, `ksz_write*`, `ksz_pread*`, `ksz_pwrite*`, `ksz_prmw*`, and chip-family predicates like `is_ksz8`, `is_lan937x`, `ksz_is_sgmii_port`.
- Regmap config macros `KSZ_REGMAP_TABLE` and `KSZ8463_REGMAP_TABLE` used by the SPI frontend.

Dependencies/integration:
- Pulls in kernel regmap, DSA, PHY, PCS/XPCS, IRQ, platform-data, and PTP definitions.
- Serves as the common ABI between bus layer (`ksz_spi.c`), common control plane (`ksz_common.c`), and chip-family implementation files not shown here.

Risks:
- This header is effectively the internal ABI of the driver; changes to structure layout or `ksz_dev_ops` must stay synchronized with every backend.
- Table-indexed register indirection is compact but brittle: wrong enum/table alignment silently redirects register access.
- Some helpers log on every regmap failure; repeated bus faults can be noisy.

Study notes:
- `struct ksz_chip_data` and `struct ksz_dev_ops` are the two most important types.
- The regmap macro layer explains how the same common code talks to very different SPI framing/register-width schemes.
