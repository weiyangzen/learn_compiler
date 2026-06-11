# Research: sources/bpf-next/drivers/net/dsa/microchip/lan937x.h

Source group: `group-002368-79217ac5eda6`
Grouped report: `Docs/researches/groups/group-002368-79217ac5eda6_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/lan937x.h`
Header declaring LAN937x-specific backend operations used by the common KSZ framework.

Important symbols/configuration:
- Declares hooks for reset/setup/teardown, CPU-port config, MDIO preinit and PHY address-map creation, PHY access, MTU change, phylink caps, RGMII delay setup, ageing time, and CBS credit increment programming.

Dependencies/integration:
- Referenced by `ksz_common.c` when building `lan937x_dev_ops`.
- Implies that LAN937x variants plug into the same `ksz_dev_ops` model as KSZ families, with custom MDIO and queueing behavior.

Risks:
- This file is declaration-only; correctness depends on the unseen LAN937x implementation matching these hooks and the expectations encoded in `lan937x_dev_ops`.

Study notes:
- Useful as a quick inventory of which common behaviors LAN937x overrides relative to generic KSZ9477-style handling.
