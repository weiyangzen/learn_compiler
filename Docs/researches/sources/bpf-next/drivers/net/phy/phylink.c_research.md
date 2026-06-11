# Research: sources/bpf-next/drivers/net/phy/phylink.c

Source group: `group-002701-099c40b489b5`
Grouped report: `Docs/researches/groups/group-002701-099c40b489b5_research.md`

## `sources/bpf-next/drivers/net/phy/phylink.c`
- Purpose: core phylink orchestration layer between MAC, optional PCS, optional PHY, and optional SFP hot-plug bus. It owns link validation, mode selection, state transitions, ethtool plumbing, WoL/EEE handling, and fixed-link/in-band emulation.
- Important symbols: `struct phylink` is the central state container; `phylink_create()/destroy()/start()/stop()` define lifecycle; `phylink_validate*()` constrains supported/advertised modes; `phylink_major_config()` is the main MAC/PCS reconfiguration path; `phylink_resolve()` is the async state machine worker; `phylink_pcs_neg_mode()` selects PCS negotiation mode; `phylink_ethtool_*()` and `phylink_mii_ioctl()` expose user interfaces.
- Configuration/model details: three main AN modes are tracked separately as configured/requested/active (`cfg_link_an_mode`, `req_link_an_mode`, `act_link_an_mode`); disable bits (`PHYLINK_DISABLE_*`) gate resolver behavior; PCS state has explicit startup states; capability conversion is driven by `phylink_caps_params[]`, interface max-speed helpers, and rate-matching logic.
- Dependencies: heavily coupled to phylib (`struct phy_device`, `phy_*`), PCS ops (`struct phylink_pcs_ops`), MAC ops (`struct phylink_mac_ops`), ethtool linkmode helpers, GPIO/timer/workqueue infrastructure, SFP core (`sfp_bus_*`), and firmware-node parsing (`fixed-link`, `managed = "in-band-status"`).
- Integration role: MAC drivers call into this file for lifecycle, PHY attach/detach, link change notifications, ethtool/WoL/EEE operations, and MII emulation. PCS drivers plug in via callbacks. SFP modules feed interface/media changes back through `sfp_upstream_ops`.
- Risks: concurrency is subtle (`state_mutex`, `phydev_mutex`, PHY lock ordering); behavior differs materially across fixed, PHY, and in-band modes; incorrect PCS capability reporting can force invalid mode choices; SFP interface reselection can trigger disruptive major reconfig; many paths intentionally emulate link state/MII data, so consumers must not assume a real PHY exists.
- Study notes: focus on the resolver loop and `phylink_major_config()` first; then trace creation/validation, PHY bring-up, and SFP-specific reconfiguration. The helper exports near the bottom (`phylink_decode_*`, `phylink_mii_c22_*`) are reusable PCS-driver building blocks.
