# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-ipq4019-usb.c

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-ipq4019-usb.c`
- Purpose: IPQ4019 USB PHY provider with two compatible-selected implementations: HS and SS, both modeled as reset sequences.
- Important symbols: `struct ipq4019_usb_phy`, reset lines `por_rst` and optional `srif_rst`, and separate `phy_ops` tables `ipq4019_usb_hs_phy_ops` / `ipq4019_usb_ss_phy_ops`.
- Dependencies/integration: uses reset controls, one MMIO resource, generic PHY creation from OF match data, and simple provider registration.
- Risks/study notes: the mapped MMIO base is not used anywhere in the visible file. Behavior is entirely sleep-based reset timing without hardware status reads, so it assumes reset lines are sufficient bring-up control.
