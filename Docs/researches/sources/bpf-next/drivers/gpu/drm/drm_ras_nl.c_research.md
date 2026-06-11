# Research: sources/bpf-next/drivers/gpu/drm/drm_ras_nl.c

Source group: `group-001636-8f58b2d95908`
Grouped report: `Docs/researches/groups/group-001636-8f58b2d95908_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_ras_nl.c`
- Purpose: auto-generated Generic Netlink family/ops/policy description for the DRM RAS API.
- Important symbols/config: per-command `nla_policy` arrays for `GET_ERROR_COUNTER` do/dump; `drm_ras_nl_ops[]` split-op table mapping commands to handlers with `GENL_ADMIN_PERM`; `drm_ras_nl_family` sets name/version, `parallel_ops`, and module ownership.
- Dependencies/integration/risks: pure glue between UAPI attributes in `uapi/drm/drm_ras.h` and the hand-written handlers in `drm_ras.c`. Study this as ABI surface: command IDs, maxattr values, dump vs doit split, and admin permission requirements. Risk comes from generated/API mismatch rather than local logic.
