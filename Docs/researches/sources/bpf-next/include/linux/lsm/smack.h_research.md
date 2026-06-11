# Research: sources/bpf-next/include/linux/lsm/smack.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lsm/smack.h`
- Purpose: tiny property carrier for Smack labels.
- Important symbols: `struct lsm_prop_smack` with conditional `struct smack_known *skp`.
- Dependencies/integration: enabled only under `CONFIG_SECURITY_SMACK`.
- Risks/study notes: purely structural and config-dependent.
