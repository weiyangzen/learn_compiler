# Research: sources/bpf-next/drivers/net/ethernet/sfc/ethtool_common.h

Source group: `group-002638-db78b025c8aa`
Grouped report: `Docs/researches/groups/group-002638-db78b025c8aa_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ethtool_common.h`
Purpose: header declaring the shared ethtool helper API exported by `ethtool_common.c`.

Important symbols/configuration:
- Declares entry points grouped around driver info, logging, pause/FEC/link settings, stats, RX flow classification, RSS, reset, and module EEPROM/info.
- `efx_ethtool_get_stats()` marks the `stats` parameter unused with GCC-style `__attribute__((unused))`, documenting that only the `data` array matters in this implementation.
- Includes RSS context lifecycle functions, showing this common layer supports newer ethtool APIs beyond simple `get/set_rxfh`.

Dependencies:
- Requires kernel netdevice/ethtool types and driver-private `struct efx_nic`, `struct efx_self_tests`.
- Consumed by NIC-specific ethtool ops implementations or common driver glue.

Integration role:
- Defines the callable interface for wiring `struct ethtool_ops` in device-specific code.
- Makes the common ethtool logic reusable across multiple `sfc` NIC families.

Risks:
- Pure declaration file; main maintenance risk is drift between prototypes and implementation, especially for newer ethtool APIs with `netlink_ext_ack` and RSS context objects.

Study notes:
- Use this header as the API map before reading `ethtool_common.c`.
- Compare declared functions with Falcon’s standalone `falcon/ethtool.c` to identify which ethtool functionality was generalized later.
