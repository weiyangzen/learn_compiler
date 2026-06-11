# Research: sources/bpf-next/net/dsa/devlink.h

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dsa/devlink.h`
- Purpose: exported prototypes for DSA devlink lifecycle helpers.
- Important symbols: `dsa_port_devlink_setup/teardown`, `dsa_switch_devlink_alloc/free/register/unregister`.
- Dependencies/integration: used from DSA core setup/teardown.
- Risks/study notes: no data structures here; the narrow API reflects that the main policy lives in `devlink.c`.
