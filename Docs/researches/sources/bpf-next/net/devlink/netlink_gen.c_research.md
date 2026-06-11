# Research: sources/bpf-next/net/devlink/netlink_gen.c

Source group: `group-004055-d11aa960f609`
Grouped report: `Docs/researches/groups/group-004055-d11aa960f609_research.md`

## `sources/bpf-next/net/devlink/netlink_gen.c`
- Purpose: auto-generated generic-netlink glue for devlink from `Documentation/netlink/specs/devlink.yaml`. It centralizes attribute validation policies and the `genl_split_ops` dispatch table for 75 devlink commands.
- Important symbols/config:
  - `devlink_attr_index_range` constrains `DEVLINK_ATTR_INDEX` to `U32_MAX`.
  - `devlink_attr_param_type_validate()` validates sparse `DEVLINK_VAR_ATTR_TYPE_*` values and emits extack on bad enum input.
  - Common nested policies: `devlink_dl_port_function_nl_policy`, `devlink_dl_rate_tc_bws_nl_policy`, `devlink_dl_selftest_id_nl_policy`.
  - Per-command `nla_policy` arrays define accepted attributes, types, ranges, bitmasks, and nested layouts.
  - `devlink_nl_ops[75]` maps each command to `pre_doit`, `doit`/`dumpit`, policy, `maxattr`, and privilege flags like `GENL_ADMIN_PERM`.
- Dependencies: kernel netlink/genetlink APIs, `uapi/linux/devlink.h`, and many handler functions declared in `netlink_gen.h` and implemented elsewhere (`port.c`, `param.c`, `rate.c`, `region.c`, `resource.c`, `sb.c`, etc.).
- Integration role: this file is the ABI-facing validator/dispatcher. Runtime semantics live in the handwritten handlers; this layer determines which attributes can reach them and under what command mode (`do` vs `dump`).
- Risks:
  - Generated file: manual edits would be lost; schema drift must be fixed in YAML/regeneration path.
  - `maxattr` boundaries vary by command; mistakes in schema generation would silently alter userspace ABI acceptance.
  - Validation is sometimes intentionally relaxed (`GENL_DONT_VALIDATE_*`), so deeper semantic checks remain the handler’s responsibility.
- Study notes: read this first to understand the public command surface and required attributes, then jump to the corresponding `devlink_nl_*` handler implementation.
