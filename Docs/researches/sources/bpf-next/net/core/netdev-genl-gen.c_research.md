# Research: sources/bpf-next/net/core/netdev-genl-gen.c

Source group: `group-004049-efe89965231c`
Grouped report: `Docs/researches/groups/group-004049-efe89965231c_research.md`

## `sources/bpf-next/net/core/netdev-genl-gen.c`
- Purpose: auto-generated generic-netlink family definition and attribute policies for the `netdev` YNL spec.
- Important symbols/config:
  - Range validators for page-pool ids/ifindex and NAPI defer IRQs.
  - Shared nested policies: `netdev_lease_nl_policy`, `netdev_page_pool_info_nl_policy`, `netdev_queue_id_nl_policy`.
  - Per-command policies and `genl_split_ops` entries for device, page-pool, queue, NAPI, qstats, DMA-buf bind, and queue-create commands.
  - `netdev_nl_family` defines family metadata, multicast groups, `parallel_ops`, and per-socket private storage hooks.
- Dependencies:
  - Generic netlink core, `<uapi/linux/netdev.h>`, `netdev_netlink.h`, config guards `CONFIG_PAGE_POOL` and `CONFIG_PAGE_POOL_STATS`.
- Integration role: generated ABI glue between the YAML netlink spec and manually implemented command handlers such as `netdev_nl_dev_get_doit()`.
- Risks:
  - Since it is generated, manual edits are not durable; spec changes must flow through regeneration.
  - Policy correctness is the key safety property here; handler bugs would live elsewhere.
- Study notes:
  - This file is mostly schema-to-kernel translation. For behavior, pair each op entry with the implementation named in the function pointer.
