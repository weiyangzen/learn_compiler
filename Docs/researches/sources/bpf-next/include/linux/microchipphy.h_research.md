# Research: sources/bpf-next/include/linux/microchipphy.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/microchipphy.h`
Purpose: vendor-specific register definitions for Microchip LAN88xx/LAN78xx PHY families.

Important symbols/configuration:
- Interrupt mask/status register addresses and per-bit definitions (`LAN88XX_INT_MASK*`, `LAN88XX_INT_STS*`).
- Extended page access constants and mode control bits for MDI/MDIX selection.
- MMD register numbers for chip ID/revision and LAN78xx embedded PHY LED/control registers.
- DSP/test-register access constants (`LAN88XX_EXT_PAGE_ACCESS_TR`, `*_TR_*`) and Ardennes-specific PHY config bit.

Dependencies/integration: macro-only companion header for Microchip PHY drivers; callers are expected to know MDIO/MMD/page-selection sequencing.

Risks:
- The suffix `_` naming style mirrors datasheet bits, but makes accidental typo/readability issues more likely.
- Mixed page spaces and MMD spaces mean wrong access path can silently hit the wrong register.
- `LAN88XX_INT_MASK_RX__ER_` vs `LAN88XX_INT_STS_RX_ER_` spelling mismatch is notable and worth checking when grepping users.

Study notes: combine this with PHY driver code to see which bits are latched/cleared-on-read versus configuration-only.
