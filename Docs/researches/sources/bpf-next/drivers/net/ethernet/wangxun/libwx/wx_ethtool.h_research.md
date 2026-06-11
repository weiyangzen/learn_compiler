# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_ethtool.h

Source group: `group-002673-b727bccfbb02`
Grouped report: `Docs/researches/groups/group-002673-b727bccfbb02_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_ethtool.h`
Purpose: public prototypes for the shared ethtool helpers used by PF/VF drivers in this library.

Important symbols/configuration:
- Declares all exported hooks from `wx_ethtool.c`, including stats, link settings, WoL, pause, ring/coalesce, RSS, message level, timestamp info, PTP stats, and VF ops setup.
- Function signatures match modern ethtool kernel interfaces (`kernel_ethtool_ringparam`, `kernel_ethtool_coalesce`, `ethtool_rxfh_param`, `ethtool_rxfh_fields`).

Dependencies:
- Depends on kernel netdevice/ethtool types and the shared `struct wx`-based implementation, though the struct itself is opaque here.

Integration role:
- Serves as the API boundary for board-specific drivers to reuse the common ethtool implementation.

Risks:
- Header is prototype-only; behavioral coupling is implicit. Consumers must match the feature/flag expectations of `wx_ethtool.c`.

Study notes:
- Useful index for which ethtool operations are centralized in `libwx` versus implemented per-device elsewhere.
