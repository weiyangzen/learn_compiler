# Research: sources/bpf-next/include/uapi/linux/ovpn.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/ovpn.h`
Purpose: auto-generated generic-netlink UAPI for the kernel OpenVPN family. Core pieces are family metadata (`OVPN_FAMILY_NAME`, `OVPN_FAMILY_VERSION`), enums for cipher algorithms, delete reasons, key slots, command IDs, and flat attribute ID spaces (`OVPN_A_*` groups). Risks/study: because the file is generated from YAML, numeric stability matters more than source aesthetics; consumers should treat it as schema output and keep generation source in sync rather than hand-edit assumptions here.
