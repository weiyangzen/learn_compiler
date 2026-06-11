# Research: sources/bpf-next/drivers/net/ieee802154/mcr20a.h

Source group: `group-002683-4b61182fb545`
Grouped report: `Docs/researches/groups/group-002683-4b61182fb545_research.md`

## `sources/bpf-next/drivers/net/ieee802154/mcr20a.h`
- Purpose: Register map and bitfield header for the MCR20A direct and indirect register spaces.
- Important symbols/config: Defines DAR/IAR register addresses, IRQ bits, PHY control masks, source-address-match controls, frame-filter bits, power/clock fields, and other hardware constants consumed by `mcr20a.c`.
- Dependencies/integration: Pure hardware ABI layer for the MCR20A driver; regmap accessors in the `.c` file depend on these constants matching the device specification exactly.
- Risks/study notes: Large hardware header with many shift/mask relationships; small definition mistakes here would silently corrupt register programming. It also contains at least one visibly suspicious token, `BIT(AR_ANT_AGC_CTRL_ANTX_SHIFT)`, worth verifying because the `AR_...` symbol is not defined in this file.
