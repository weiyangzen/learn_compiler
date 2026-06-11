# Research: sources/bpf-next/drivers/android/binder_netlink.c

Source group: `group-001040-f03b16f188da`
Grouped report: `Docs/researches/groups/group-001040-f03b16f188da_research.md`

## `sources/bpf-next/drivers/android/binder_netlink.c`
- **Purpose:** Auto-generated generic-netlink family definition for binder.
- **Important symbols/config:** Empty `binder_nl_ops[]`, multicast group table with `BINDER_NLGRP_REPORT`, `binder_nl_family`.
- **Dependencies:** Generic netlink core and generated UAPI header `binder_netlink.h`.
- **Integration role:** Registers a binder netlink family with multicast support; actual commands are absent in this visible file, so current visible functionality is family/group declaration only.
- **Risks:** Since `split_ops` is empty, any expected command handling must live elsewhere or is not yet implemented. Regeneration is the intended edit path.
- **Study notes:** Treat this as generated ABI scaffolding tied to `Documentation/netlink/specs/binder.yaml`.
