# Research: sources/bpf-next/net/devlink/netlink_gen.h

Source group: `group-004055-d11aa960f609`
Grouped report: `Docs/researches/groups/group-004055-d11aa960f609_research.md`

## `sources/bpf-next/net/devlink/netlink_gen.h`
- Purpose: generated header exporting the netlink policies/ops table and declaring every devlink netlink entrypoint used by the generated dispatcher.
- Important symbols/config:
  - Extern policy arrays for nested attrs: port function, rate TC bandwidths, selftests.
  - `extern const struct genl_split_ops devlink_nl_ops[75];`
  - Prototypes for common pre/post hooks (`devlink_nl_pre_doit*`, `devlink_nl_post_doit*`) and all command handlers.
- Dependencies: same generated spec lineage as `netlink_gen.c`; includes `netlink.h`, `genetlink.h`, `uapi/linux/devlink.h`.
- Integration role: the contract boundary between generated command registration and handwritten devlink subsystem implementations.
- Risks:
  - Prototype/implementation mismatch would break build or dispatch.
  - Array size `75` is part of the generated interface and must stay aligned with `netlink_gen.c`.
- Study notes: use as an index of all supported devlink netlink handlers and shared entry hooks.
