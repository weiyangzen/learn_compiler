# Research: sources/bpf-next/drivers/net/phy/bcm87xx.c

Source group: `group-002693-9b00589ca3b9`
Grouped report: `Docs/researches/groups/group-002693-9b00589ca3b9_research.md`

## `sources/bpf-next/drivers/net/phy/bcm87xx.c`
- Purpose: simple Clause 45 10G Broadcom PHY driver for BCM8706/8727, with optional device-tree register initialization.
- Important symbols/config: `bcm87xx_of_reg_init()` parses `broadcom,c45-reg-init` tuples of `<devid reg mask value>` and applies them at init. `bcm87xx_read_status()` determines link by checking PMD signal detect, PCS status, and PHYXS lane status.
- Dependencies: OF support under `CONFIG_OF_MDIO`, MMD read/write helpers, generic phylib interrupt machine trigger.
- Integration role: `match_phy_device()` matches against `phydev->c45_ids.device_ids[4]` instead of standard Clause 22 ID matching, reflecting Clause 45 packaging. `config_aneg()` is unsupported and returns `-EINVAL`.
- Risks: status handling hardcodes a 10G-only link model and sets `speed=10000`, `duplex=1` when all sub-blocks are good; no broader mode negotiation is represented. DT register override is powerful but easy to misconfigure.
- Study notes: this is effectively a fixed-function 10G PHY driver with a DT-based escape hatch for board-specific tuning.
