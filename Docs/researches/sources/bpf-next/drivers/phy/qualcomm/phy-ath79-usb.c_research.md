# Research: sources/bpf-next/drivers/phy/qualcomm/phy-ath79-usb.c

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-ath79-usb.c`
- Purpose: Atheros AR71xx/9xxx USB PHY provider implemented purely as reset-line choreography.
- Important symbols: `struct ath79_usb_phy`, mandatory `reset`, optional `no_suspend_override`, and the `power_on`/`power_off` ops. The comment explains the suspend-override signal is inverted.
- Dependencies/integration: uses reset controller handles, generic PHY creation, and simple OF xlate for `qca,ar7100-usb-phy`.
- Risks/study notes: correctness depends on reset ordering and the inverted optional line semantics. Error recovery explicitly undoes partially applied reset changes.
