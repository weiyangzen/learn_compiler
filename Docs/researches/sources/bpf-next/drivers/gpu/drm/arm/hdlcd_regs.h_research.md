# Research: sources/bpf-next/drivers/gpu/drm/arm/hdlcd_regs.h

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/hdlcd_regs.h`
Pure register/bitfield definition file for the HDLCD controller, including timing, framebuffer, interrupt, polarity, pixel-format, bus, and size-limit constants. It is ABI-relevant because all MMIO programming in the HDLCD driver uses these offsets and masks directly. Risk/study note: max resolution and bytes-per-pixel encoding are hardcoded assumptions here, so any hardware variant mismatch would surface as subtle register programming bugs.
