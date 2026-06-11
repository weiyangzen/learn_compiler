# Research: sources/bpf-next/include/uapi/linux/ila.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/ila.h`
- Purpose: generic netlink UAPI for Identifier Locator Addressing (ILA).
- Important symbols: `ILA_GENL_NAME`, `ILA_GENL_VERSION`; attrs `ILA_ATTR_*`; commands `ILA_CMD_*`; direction bits `ILA_DIR_*`; checksum modes, address types, hook types.
- Dependencies/integration: standalone generic netlink API for ILA mapping and behavior configuration.
- Risks: several attrs are plain integers whose meaning depends on enum namespaces (`CSUM_MODE`, `IDENT_TYPE`, `HOOK_TYPE`); no structs, so correct attr typing/nesting is entirely message-driven.
- Study notes: conceptual model is mapping locator/identifier tuples to routing hooks with checksum adjustment policy.
