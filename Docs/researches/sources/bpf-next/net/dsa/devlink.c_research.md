# Research: sources/bpf-next/net/dsa/devlink.c

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dsa/devlink.c`
- Purpose: adapts DSA switch operations to the generic devlink API and manages DSA devlink object/port lifecycle.
- Important symbols: `dsa_devlink_ops`, `dsa_port_devlink_setup/teardown`, `dsa_switch_devlink_alloc/free/register/unregister`, exported wrappers for params/resources/regions.
- Dependencies/integration: delegates almost all functionality to `ds->ops->devlink_*` callbacks; uses `devlink_port_*`, `devlink_alloc/free`, `devl_*` resource helpers.
- Behavior: initializes one devlink instance per switch and one devlink port per DSA port, with port flavour derived from DSA port type and `switch_id` derived from the tree index.
- Risks/study notes: most methods are optional and return `-EOPNOTSUPP`; resource registration helpers take `devl_lock`, so caller-visible behavior assumes devlink locking discipline.
