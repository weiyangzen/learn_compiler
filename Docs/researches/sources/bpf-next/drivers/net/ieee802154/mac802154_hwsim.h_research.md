# Research: sources/bpf-next/drivers/net/ieee802154/mac802154_hwsim.h

Source group: `group-002683-4b61182fb545`
Grouped report: `Docs/researches/groups/group-002683-4b61182fb545_research.md`

## `sources/bpf-next/drivers/net/ieee802154/mac802154_hwsim.h`
- Purpose: Public command/attribute definitions for the `mac802154_hwsim` generic-netlink interface.
- Important symbols/config: Enumerates `MAC802154_HWSIM_CMD_*`, `MAC802154_HWSIM_ATTR_*`, and `MAC802154_HWSIM_EDGE_ATTR_*`, defining the control-plane ABI for radios and edges.
- Dependencies/integration: Included by the simulator implementation and implicitly by any user space that wants to manage simulated radios over netlink.
- Risks/study notes: The visible `#define MAC802154_HWSIM_CMD_MAX (__MAC802154_HWSIM_MAX - 1)` references `__MAC802154_HWSIM_MAX`, but this file defines `__MAC802154_HWSIM_CMD_MAX`; that looks like a typo or at least a header-level correctness point to verify in builds.
