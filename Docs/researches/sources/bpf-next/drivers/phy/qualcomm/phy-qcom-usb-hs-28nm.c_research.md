# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-usb-hs-28nm.c

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-usb-hs-28nm.c`
- Purpose: Qualcomm 28nm USB HS PHY driver with explicit clock/reset/regulator sequencing, optional init table playback, retention control, and DP/DM wake interrupt setup.
- Important symbols/config: `struct hsphy_data` carries an optional `init_seq`; `init_seq_femtophy[]` is the only visible sequence. `hsphy_priv` stores the two reset lines (`phy`, `por`), three clocks, three regulators, and current PHY mode.
- Dependencies/integration: generic PHY plus OF match data. Separate `.init/.exit` and `.power_on/.power_off` split clock/reset sequencing from regulator/retention handling.
- Runtime behavior: `.init` enables clocks, toggles `phy_reset`, replays the optional init table, then does a POR reset that also clears retention. `.power_on/.power_off` only manage rails and high-voltage interrupt/retention behavior.
- Risks/study notes: there is no runtime PM support here, so low-power transitions depend on explicit PHY calls. Regulator loads are set in probe but never dropped back to zero on remove/power-off. High-voltage wake interrupt behavior is entirely mode-derived and assumes the mode has been kept current by the caller.
