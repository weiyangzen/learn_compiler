# Research: sources/bpf-next/drivers/android/binder_netlink.h

Source group: `group-001040-f03b16f188da`
Grouped report: `Docs/researches/groups/group-001040-f03b16f188da_research.md`

## `sources/bpf-next/drivers/android/binder_netlink.h`
- **Purpose:** Generated header exposing binder generic-netlink family declarations.
- **Important symbols/config:** `BINDER_NLGRP_REPORT` enum value and `extern struct genl_family binder_nl_family`.
- **Dependencies:** Netlink/genetlink headers and UAPI binder netlink definitions.
- **Integration role:** Shared declaration point for binder code that needs to register or reference the netlink family.
- **Risks:** Generated file; manual edits would be lost.
- **Study notes:** Minimal by design; pair with `binder_netlink.c` and the YAML spec.
