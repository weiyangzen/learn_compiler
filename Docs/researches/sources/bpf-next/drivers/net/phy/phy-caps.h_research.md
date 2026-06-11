# Research: sources/bpf-next/drivers/net/phy/phy-caps.h

Source group: `group-002699-66196256ba9e`
Grouped report: `Docs/researches/groups/group-002699-66196256ba9e_research.md`

## `sources/bpf-next/drivers/net/phy/phy-caps.h`
- Purpose: Internal header for link capability conversions among ethtool linkmodes, abstract capability bits, interface types, and media groupings.
- Important symbols/config:
  - `enum` capability IDs (`LINK_CAPA_10HD` through `LINK_CAPA_1600000FD`) and `LINK_CAPA_ALL`.
  - `struct link_capabilities` ties a speed/duplex pair to an ethtool linkmode mask.
  - Declares lookup/conversion helpers such as `phy_caps_lookup()`, `phy_caps_from_interface()`, `phy_caps_medium_get_supported()`.
- Dependencies:
  - Internal-only header built on `<linux/ethtool.h>` and `<linux/phy.h>`.
- Integration role:
  - Supports phylib’s capability reasoning, max-speed filtering, interface-to-capability mapping, and media classification.
- Risks:
  - Header only; behavior is elsewhere. The enum ordering is ABI-relevant only inside phylib internals, so consumers must treat it as implementation detail.
- Study notes:
  - Useful as a map of the capability abstraction layer, especially when tracing how supported/advertised masks are constructed.
