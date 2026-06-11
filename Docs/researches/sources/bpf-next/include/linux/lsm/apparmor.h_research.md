# Research: sources/bpf-next/include/linux/lsm/apparmor.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lsm/apparmor.h`
- Purpose: tiny per-object/property carrier for exposing AppArmor state through shared LSM property structures.
- Important symbols: `struct lsm_prop_apparmor` with conditional `struct aa_label *label`.
- Dependencies/integration: field only exists under `CONFIG_SECURITY_APPARMOR`; used as one facet of a larger `lsm_prop` composition elsewhere.
- Risks/study notes: object layout changes with config, so consumers must use accessor abstractions rather than assuming the field is always present.
