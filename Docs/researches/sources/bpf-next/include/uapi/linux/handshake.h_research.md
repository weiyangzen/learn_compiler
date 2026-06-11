# Research: sources/bpf-next/include/uapi/linux/handshake.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/handshake.h`
Purpose: Auto-generated generic-netlink UAPI for the `handshake` family.
Important symbols: `HANDSHAKE_FAMILY_NAME/VERSION`, enums for handler classes, message/auth types, per-command attribute spaces (`HANDSHAKE_A_ACCEPT_*`, `HANDSHAKE_A_DONE_*`), commands `HANDSHAKE_CMD_READY/ACCEPT/DONE`, and multicast groups.
Dependencies/integration: Generated from YAML (`Documentation/netlink/specs/handshake.yaml`), so it is part of the YNL/netlink spec pipeline and should match machine-readable schemas elsewhere.
Risks/study notes: Auto-generated headers are usually source-of-truth for ABI numbers, so hand edits are forbidden. Separate attribute namespaces per operation imply userspace decoders must scope attributes by command.
