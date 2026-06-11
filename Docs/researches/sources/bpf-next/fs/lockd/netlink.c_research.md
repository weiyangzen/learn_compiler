# Research: sources/bpf-next/fs/lockd/netlink.c

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/lockd/netlink.c`
- Purpose: auto-generated Generic Netlink family registration for lockd control operations.
- Important symbols: attribute policy `lockd_server_set_nl_policy`; ops table `lockd_nl_ops[]` with `LOCKD_CMD_SERVER_SET` and `LOCKD_CMD_SERVER_GET`; exported `struct genl_family lockd_nl_family`.
- Dependencies/configuration: generated from `Documentation/netlink/specs/lockd.yaml`; handlers are declared in `netlink.h` and implemented elsewhere; `parallel_ops = true`, `netnsok = true`.
- Integration role: exposes a structured userspace control plane for per-netns lockd server settings such as grace time and TCP/UDP ports.
- Risks: file is generated, so edits belong in the YAML spec or generator flow; kernel/user ABI is tied to `uapi/linux/lockd_netlink.h`.
- Study notes: read with `netlink.h` and `netns.h`; this file contains only registration/policy, not business logic.
