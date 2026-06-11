# Research: sources/bpf-next/include/linux/phy/phy-hdmi.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phy/phy-hdmi.h`
- Purpose: HDMI PHY configuration payload.
- Important symbols/config: `enum phy_hdmi_mode` (`TMDS`, `FRL`) and `struct phy_configure_opts_hdmi` with `bpc` plus a union of TMDS character rate or FRL lane/rate parameters.
- Dependencies/integration: intended for generic PHY configuration paths under `PHY_MODE_HDMI`.
- Risks/study notes: the union makes mode interpretation external; callers and providers must agree out-of-band whether TMDS or FRL is active.
