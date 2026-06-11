# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_reg.h

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_reg.h`
- Purpose: Hardware register map and bit definitions for MHCCIF, PCIe MAC, DPMAIF, reset, PM, and interrupt blocks.
- Important symbols: H2D/D2H channel IDs, resume-state enums, interrupt enum `enum t7xx_int`, ATR offsets, DPMAIF register bases and masks, host event encodings.
- Dependencies/integration: This is the hardware ABI header consumed by nearly all low-level t7xx implementation files.
- Risks: There is a duplicate `#define MISC_RESET_TYPE_PLDR BIT(26)` in the same header. All offsets are bare constants; readers must keep track of which BAR/base each block is relative to.
- Study notes: For this subset, treat this as the register dictionary backing MHCCIF, PM suspend/resume, and DPMAIF descriptor/ring setup.
