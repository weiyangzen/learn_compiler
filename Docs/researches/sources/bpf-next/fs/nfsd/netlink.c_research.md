# Research: sources/bpf-next/fs/nfsd/netlink.c

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/netlink.c`
- Purpose: auto-generated generic-netlink family definition for nfsd control operations.
- Important symbols: attribute policies like `nfsd_sock_nl_policy` and `nfsd_version_nl_policy`; split-op table `nfsd_nl_ops`; exported family object `nfsd_nl_family`.
- Dependencies/configuration: generated from `Documentation/netlink/specs/nfsd.yaml`; relies on `uapi/linux/nfsd_netlink.h` enums and on doit/dumpit handlers declared elsewhere.
- Integration role: exposes an admin/control plane for RPC status, thread counts, protocol version settings, listener sockets, and pool mode.
- Risks: because this is generated glue, manual edits are not durable. Policy arrays define ABI validation, so mismatches with handler expectations elsewhere would be hard-to-debug userspace breakage.
- Study notes: this file contains no business logic; it is mainly schema and dispatch registration.
