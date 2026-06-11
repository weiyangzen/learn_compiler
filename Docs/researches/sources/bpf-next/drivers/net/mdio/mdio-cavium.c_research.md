# Research: sources/bpf-next/drivers/net/mdio/mdio-cavium.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-cavium.c`
Purpose: Shared clause 22/45 transaction backend for Cavium/Octeon/Thunder MDIO controllers.

Important symbols/config: Mode switcher `cavium_mdiobus_set_mode()`, C45 address phase `cavium_mdiobus_c45_addr()`, and read/write helpers using `SMI_*` unions from the header. Timeouts are manual decrement loops around CSR polling.

Dependencies/integration: Paired with `mdio-cavium.h` register definitions and used by platform-specific wrappers like `mdio-octeon.c`.

Risks/study notes: Uses `__delay(1000)` rather than sleep/poll helpers, so timing assumptions are architecture-specific. Read success depends on hardware `val` bits, returning `-EIO` otherwise.
