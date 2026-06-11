# Research: sources/bpf-next/drivers/net/ethernet/broadcom/Kconfig

Source group: `group-002398-15ef66195ca1`
Grouped report: `Docs/researches/groups/group-002398-15ef66195ca1_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/Kconfig`
- Purpose: Kconfig menu for Broadcom Ethernet drivers, including legacy PCI NICs, SoC MACs, and the `BCMASP` ASP 2.0 platform driver.
- Important symbols/configuration: `NET_VENDOR_BROADCOM` gates the subtree; `BCMASP` is a tristate depending on `ARCH_BRCMSTB || COMPILE_TEST` and `OF`, defaults on for `ARCH_BRCMSTB`, and selects `PHYLIB`, `MDIO_BCM_UNIMAC`, and `PAGE_POOL`.
- Dependencies: expresses build-time dependencies for each driver on PCI, OF, PHYLIB, PTP, HWMON, SR-IOV, etc. `BCMASP`’s selects match what the source visibly uses: phylib, MDIO, page-pool.
- Integration role: build-system entry point for whether the ASP 2.0 sources are compiled at all and what kernel subsystems are automatically pulled in.
- Risks: no code risk, but configuration controls expected feature surface. `BCMASP` being `COMPILE_TEST`-enabled means portability build coverage is intended even off Broadcom STB targets.
- Study notes: the Attansic `atl2` sources are unrelated to this Kconfig file; the manifest mixes two vendor subtrees, so keep Atheros and Broadcom contexts separate.
