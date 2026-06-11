# Research: sources/bpf-next/net/ethtool/mse.c

Source group: `group-004059-949fef87abe9`
Grouped report: `Docs/researches/groups/group-004059-949fef87abe9_research.md`

## `sources/bpf-next/net/ethtool/mse.c`
- Purpose: generic-netlink GET handler for PHY MSE snapshots and capabilities.
- Important symbols: `mse_prepare_data()` locks the PHY, checks `get_mse_capability` / `get_mse_snapshot`, and fills `phy_mse_capability` plus dynamically allocated `snapshots`. `mse_get_channels()` prioritizes per-channel A-D, then worst-channel, then link-wide snapshots. `mse_fill_reply()` serializes capabilities and per-channel nested attributes.
- Dependencies: PHY driver hooks, `ethnl_req_get_phydev()`, and PHY-aware netlink header policy.
- Integration role: per-PHY telemetry endpoint, exposed through the shared ethnl per-PHY dump/get infrastructure.
- Risks: snapshot allocation is fixed to 4 entries because channels A-D are the maximum explicit channel set; priority fallback means reply shape changes by PHY capability. Callers must not assume all channel nests appear together.
- Study notes: good example of a read-only per-PHY ethnl command with dynamic nested reply content and explicit cleanup hook.
