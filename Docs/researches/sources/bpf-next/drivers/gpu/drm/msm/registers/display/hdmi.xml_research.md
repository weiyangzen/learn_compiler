# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/display/hdmi.xml

Source group: `group-001726-4b443f416ae7`
Grouped report: `Docs/researches/groups/group-001726-4b443f416ae7_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/display/hdmi.xml`
- Purpose: comprehensive HDMI controller and multiple HDMI PHY/PLL generations, including HDCP, DDC, CEC, audio/infoframes, hotplug, and several PHY families.
- Important symbols: main `HDMI` domain covers `CTRL`, audio/ACR/infoframe/generic packet regs, HDCP control/status/DDC/SHA, DDC transaction engine, HPD, CEC, video timing, and PHY reset. Additional domains describe legacy PHYs (`HDMI_8x60`, `HDMI_8960`, `HDMI_8x74`), multiple PLLs, and newer QSERDES-based PHY blocks (`HDMI_PHY_QSERDES_COM`, `HDMI_PHY_QSERDES_TX_LX`, `HDMI_8996_PHY`, `HDMI_8998_PHY*`).
- Dependencies/config: standalone XML, but semantically layered: protocol engine + several incompatible PHY implementations in one file.
- Integration role: central display-output hardware description spanning controller-side packetization/protection/control and the SoC-specific PHY programming required to drive the HDMI link.
- Risks: many bitfields are explicitly “guessing” from driver comments; there are duplicate offsets with alternate names in QSERDES COM blocks, suggesting revision aliases rather than simultaneous registers. This file is powerful for reverse engineering but not a source of absolute truth.
- Study notes: first isolate the top-level `HDMI` controller block, then DDC/HDCP/CEC sub-engines, then treat each PHY domain independently by SoC family.
