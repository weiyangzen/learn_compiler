# Research: sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_sdvo_regs.h

Source group: `group-001643-37644019d1ee`
Grouped report: `Docs/researches/groups/group-001643-37644019d1ee_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_sdvo_regs.h`
- Purpose: SDVO protocol definition header: output bitmasks, packed command/response structures, I2C register addresses, command opcodes, enhancement enums, HDMI/TV/LVDS protocol constants.
- Important symbols: `struct psb_intel_sdvo_caps`, `struct psb_intel_sdvo_dtd`, `SDVO_I2C_*`, `SDVO_CMD_*`, `struct psb_intel_sdvo_tv_format`, `struct psb_intel_sdvo_enhancements_reply`, HDMI encode/colorimetry constants, and `SDVO_NEED_TO_STALL`.
- Dependencies/integration: directly paired with `psb_intel_sdvo.c`; packed structs and bitfields define the wire format exchanged with the SDVO device over I2C, so structure size checks in the C file rely on this header.
- Risks: heavy use of packed bitfields makes layout/compiler assumptions critical; some comments/names carry old Intel naming and typos (`SDVO_DTD_SDVO_FLAS`), so semantic intent must be verified against actual usage.
- Study notes: treat this as the SDVO “firmware protocol” companion to the MMIO register header; compare command IDs here with the debug command table in `psb_intel_sdvo.c`.
