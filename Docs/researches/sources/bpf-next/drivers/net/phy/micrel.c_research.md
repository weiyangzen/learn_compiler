# Research: sources/bpf-next/drivers/net/phy/micrel.c

Source group: `group-002696-f9adeaa05059`
Grouped report: `Docs/researches/groups/group-002696-f9adeaa05059_research.md`

## `sources/bpf-next/drivers/net/phy/micrel.c`
- Purpose: Large multi-family Micrel/Microchip PHY driver covering classic KSZ parts, switch-integrated PHYs, and newer LAN88xx/LAN88x4/LAN9645x devices. It combines common PHY handling, errata programming, cable test, stats, SQI/MSE, MDIX management, clocks, GPIO/LED tuning, and substantial PTP support.
- Important symbols/config:
  - Type/config tables: `struct kszphy_type` describes per-family quirks such as LED register, interrupt polarity mask, cable-diag register, pair mask, DLL delay bits, and strap-feature support. Instances like `ksz8081_type`, `ksz9131_type`, `lan8814_type`, `lan8841_type` parameterize many code paths.
  - Shared/private state:
    - `struct kszphy_priv` stores clock, LED mode, cached stats, PTP state, cable-test restore state.
    - `struct lan8814_shared_priv` shares package-level PTP clock state across multi-PHY packages.
    - `struct lan8842_priv` carries revision/PTP/stat state for LAN8842.
  - Core helpers:
    - Extended register access: `kszphy_extended_read/write`.
    - Interrupt and LED setup: `kszphy_config_intr`, `kszphy_setup_led`, `kszphy_parse_led_mode`.
    - RMII clock selection and reset persistence: `kszphy_rmii_clk_sel`, `kszphy_config_reset`, suspend/resume helpers.
  - Family-specific behavior:
    - KSZ80xx/88xx: MDIX config/readback, fiber mode, broadcast/NAND-tree disable, cable diagnostics.
    - KSZ9021/9031/9131: DT-driven RGMII skew programming, delay-mode setup, FLP/EDPD tuning, master-force workaround, errata handling, loopback.
    - KSZ9477: errata MMD write table, RX error stats, SQI/MSE APIs.
    - LAN8814/LAN8841/LAN8842/LAN9645x: extended-page accessors (`lanphy_*_page_reg`), link/FLF tuning, package-level/shared PTP, perout/extts GPIO routing, timestamp FIFOs, in-band config, errata programming, fast-link-down tunable, PHY stats.
  - Registration: `ksphy_driver[]` enumerates many `phy_driver` entries with per-model callbacks.
- Dependencies: broad use of phylib/genphy, ethtool netlink cable-test and PHY stats APIs, device tree (`of_*`), clocks, GPIO descriptors, PTP core/timestamping, skb queues, shared PHY package helpers, MMD/page accessors.
- Integration role: this is the main implementation unit for a wide slice of Micrel/Microchip Ethernet PHY support; the driver table is the dispatch nexus mapping PHY IDs to common and model-specific behaviors.
- Risks/study notes:
  - Extremely stateful file: page switching, MMD transactions, shared-package state, and PTP FIFOs make control flow hard to audit.
  - Hardware errata dominate many init paths; correctness depends on exact register sequences and timing (`usleep_range`, poll loops, forced speed changes).
  - There are several near-duplicate PTP flows (`lan8814_*` vs `lan8841_*`) and cable-test flows (`ksz9x31_*` vs `ksz886x_*`), increasing drift risk.
  - Some helpers ignore or partially check return values during multi-step programming; failures can leave partially configured hardware.
  - Best study order: `kszphy_type`/private structs -> common probe/reset/interrupt helpers -> one simple family (KSZ8081/KSZ9031) -> LAN8814/LAN8841 PTP block -> final `ksphy_driver[]` dispatch table.
