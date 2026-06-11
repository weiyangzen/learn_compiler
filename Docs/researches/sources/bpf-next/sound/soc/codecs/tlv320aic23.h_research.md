# Research: sources/bpf-next/sound/soc/codecs/tlv320aic23.h

Source group: `group-004323-7ce940f9dab6`
Grouped report: `Docs/researches/groups/group-004323-7ce940f9dab6_research.md`

## `sources/bpf-next/sound/soc/codecs/tlv320aic23.h`
- Purpose: shared register definitions and exported API declarations for the AIC23 core.
- Important symbols/config: declares `tlv320aic23_regmap` and `tlv320aic23_probe()`, register indices, power/DIGT/ANLG bitfields, sample-rate control bits, and helper constants for volume/sidetone ranges.
- Dependencies/integration: used by the core plus both I2C/SPI wrappers; effectively defines the programmer-facing ABI for the codec’s 7-bit register / 9-bit value protocol.
- Risks/study notes: many control semantics in `tlv320aic23.c` depend directly on these constants, especially the sidetone mapping and sample-rate register construction.
