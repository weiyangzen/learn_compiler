# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_regs.h

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_regs.h`
Purpose: master hardware register and bitfield map for Loongson display controllers, including PLLs, CRTC registers, interrupts, DVO, cursors, GPIO-I2C, HDMI PHY/interface/infoframe registers, and vblank counters. Important symbols include `CFG_*`, `INT_*`, `CURSOR_*`, `HDMI_*`, per-pipe register offsets, and chip config-register bases; most MMIO programming elsewhere is just structured use of this file. Risks/study notes: this is effectively the driver’s hardware ABI, and dense HDMI definitions such as the `LSDC_HDMI1_AVI_*` block are the kind of area to audit carefully when behavior looks wrong.
