# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_output_7a2000.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_output_7a2000.c`
Purpose: output implementation for LS7A2000, covering HDMI/VGA-capable pipes, connector detection, HDMI PHY/interface enable/disable, AVI infoframe programming, per-connector debugfs, and HDMI PHY PLL setup. Important symbols are `ls7a2000_hdmi_atomic_mode_set`, `ls7a2000_hdmi_phy_pll_config`, `ls7a2000_hdmi_set_avi_infoframe`, and `ls7a2000_output_init()`. Risks/study notes: the AVI infoframe packing path uses raw pointer casts into a byte buffer and depends on register layout details, so it is sensitive to alignment/endianness assumptions; the HDMI register definitions used here are worth cross-checking because the register map is dense and easy to mistype.
