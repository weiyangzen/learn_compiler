# Research: sources/bpf-next/include/linux/mfd/lochnagar1_regs.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/lochnagar1_regs.h`
Purpose: Lochnagar1-specific register and bitfield map, mostly for audio interface routing, clock selection, GPIO muxing, reset, LEDs, and I2C control. Important symbols: source-select registers for codec/DSP/GF/PSIA/SPDIF paths, per-AIF enable and direction bits, reset bits for DSP/codec, and a CIF mode bit in `LOCHNAGAR1_I2C_CTRL`. Dependencies/integration: used alongside `lochnagar.h` by Lochnagar1-aware drivers configuring audio routing through the board FPGA. Risks/study notes: many registers reuse the same `SRC_MASK/SRC_SHIFT` idiom, which is convenient but easy to overgeneralize; only the listed addresses support that encoding. AIF direction and enable controls are spread across several registers, so configuration order can matter in driver code.
