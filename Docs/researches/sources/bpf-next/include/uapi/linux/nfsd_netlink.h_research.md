# Research: sources/bpf-next/include/uapi/linux/nfsd_netlink.h

Source group: `group-003877-5d620d859ffb`
Grouped report: `Docs/researches/groups/group-003877-5d620d859ffb_research.md`

## `sources/bpf-next/include/uapi/linux/nfsd_netlink.h`
Purpose: auto-generated UAPI header for the `nfsd` generic netlink family. It exposes family identity, command IDs, and attribute IDs for userspace/kernel communication with the NFS server control/status interface.

Important symbols/configuration:
- `NFSD_FAMILY_NAME` = `"nfsd"`, `NFSD_FAMILY_VERSION` = `1`.
- Attribute enums define wire-level attribute IDs for several message schemas:
  - `NFSD_A_RPC_STATUS_*` for per-RPC status fields such as XID, program/version/procedure, service time, IPv4/IPv6 source/destination addresses, ports, and compound op count.
  - `NFSD_A_SERVER_*` for server settings like threads, grace/lease time, scope, min threads, filehandle key.
  - `NFSD_A_VERSION_*`, `NFSD_A_SERVER_PROTO_*`, `NFSD_A_SOCK_*`, `NFSD_A_SERVER_SOCK_*`, `NFSD_A_POOL_MODE_*`.
- Command enum `NFSD_CMD_*` covers get/set operations for RPC status, thread count, protocol versions, listeners, and pool mode.

Dependencies:
- No includes; this file is purely numeric ABI definitions.
- Generated from `Documentation/netlink/specs/nfsd.yaml`, so the YAML spec is the authoritative source for layout/semantics, not this header.

Integration role:
- Userspace netlink clients use these constants to compose and parse generic netlink messages for `nfsd`.
- Kernel and userspace must stay aligned on numeric IDs; regeneration from YNL tooling suggests machine-consumed schema compatibility.

Risks:
- Because it is generated, manual edits would diverge from the YAML spec.
- This header provides IDs only, not attribute types or nesting rules; consumers need the original netlink spec to avoid malformed messages.
- Enum stability is ABI-sensitive; inserted/reordered values would break userspace.

Study notes:
- Treat each enum as a distinct namespace for one message/object schema.
- The `_MAX` pattern is standard netlink UAPI: highest valid attribute/command is `*_MAX`, internal sentinel is `__*MAX`.
