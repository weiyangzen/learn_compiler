# Research: sources/bpf-next/drivers/net/ethernet/smsc/Kconfig

Source group: `group-002650-e30173178b91`
Grouped report: `Docs/researches/groups/group-002650-e30173178b91_research.md`

## `sources/bpf-next/drivers/net/ethernet/smsc/Kconfig`
- **Purpose:** Build-time menu and per-driver config entries for SMSC/Western Digital Ethernet drivers under `drivers/net/ethernet/smsc/`.
- **Important symbols/config:** `NET_VENDOR_SMSC` vendor gate; driver options `SMC91X`, `EPIC100`, `SMSC911X`, `SMSC911X_ARCH_HOOKS`, and `SMSC9420`; dependency and `select` rules for `CRC32`, `MII`, `PHYLIB`, `SMSC_PHY`, `GPIOLIB`.
- **Dependencies:** Hooks kernel Kconfig to architecture support and helper subsystems; `SMSC911X_ARCH_HOOKS` is an internal bool layered on top of `SMSC911X`.
- **Integration role:** Controls whether the corresponding objects in the Makefile are built and whether required helper subsystems are pulled in.
- **Risks / study notes:** Useful for understanding why drivers may be unavailable in a given build. The entries show a split between older MII-only drivers (`SMC91X`, `EPIC100`) and newer PHYLIB-based ones (`SMSC911X`, `SMSC9420`).
