# Research: sources/bpf-next/include/uapi/linux/fou.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fou.h`
- Purpose: auto-generated generic-netlink UAPI for Foo-over-UDP (FOU/GUE) management.
- Important symbols: `FOU_GENL_NAME`, `FOU_GENL_VERSION`, encapsulation type enum (`FOU_ENCAP_*`), attribute enum (`FOU_ATTR_*`), and command enum (`FOU_CMD_*`).
- Dependencies/integration/risk: generated from YAML, so numbering is protocol ABI and should not be hand-edited. Small header, but attribute coverage includes local/peer IPv4/IPv6, ports, protocol, and interface binding.
