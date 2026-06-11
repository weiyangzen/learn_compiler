# Research: sources/bpf-next/drivers/net/mdio/mdio-bcm-iproc.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-bcm-iproc.c`
Purpose: Broadcom iProc MDIO controller for clause 22 accesses.

Important symbols/config: `iproc_mdio_wait_for_idle()`, `iproc_mdio_config_clk()`, and command formatting in `MII_CTRL`/`MII_DATA` registers. Fixed clock divider `IPROC_GPHY_MDCDIV` is programmed at probe and resume.

Dependencies/integration: Simple MMIO platform driver using `mdiobus_alloc()` + `of_mdiobus_register()`. PM resume reinitializes the controller clock programming.

Risks/study notes: No clause 45 support. Poll timeout is implemented as repeated 1–2 ms sleeps up to ~1 s, so failures are slow. Manual `mdiobus_alloc/free` means error/unwind paths matter.
