# Research: sources/bpf-next/include/linux/platform_data/mv_usb.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/mv_usb.h`
Purpose: Marvell USB controller board-data API. Key symbols: OTG/host mode enums, VBUS levels, `struct mv_usb_addon_irq`, and `struct mv_usb_platform_data` with ID/VBUS IRQ hooks, OTG flags, PHY init/deinit, and VBUS control. Integration role is bridging controller code to board-specific PHY/VBUS/ID-pin handling. Risks/study: bitfield flags and callback timing likely affect OTG state-machine correctness.
