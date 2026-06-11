# Research: sources/bpf-next/include/linux/phy/phy-common-props.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phy/phy-common-props.h`
- Purpose: declarations for parsing generic PHY polarity properties from firmware nodes.
- Important symbols/config: `phy_get_rx_polarity()`, `phy_get_tx_polarity()`, and manual variants; includes DT binding constants from `dt-bindings/phy/phy.h`.
- Dependencies/integration: meant for PHY drivers consuming firmware properties via `struct fwnode_handle`.
- Risks/study notes: all functions are `__must_check`, which signals that polarity parsing failures are expected to affect bring-up correctness and should not be ignored.
