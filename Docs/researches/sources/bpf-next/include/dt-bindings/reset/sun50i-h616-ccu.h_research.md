# Research: sources/bpf-next/include/dt-bindings/reset/sun50i-h616-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun50i-h616-ccu.h`
Purpose: Allwinner H616 CCU reset bindings for buses, media, storage, networking, USB, HDMI/TV, and LVDS. Important symbols include dual EMAC and multi-port USB PHY/EHCI/OHCI coverage. Dependencies/integration: standard flat H616 CCU reset namespace. Risks/study notes: the TV/display path has many adjacent resets; board bring-up often needs careful mapping between HDMI, TVE, and TCON blocks.
