# Research: sources/bpf-next/include/linux/lsm/bpf.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lsm/bpf.h`
- Purpose: tiny property carrier for BPF LSM security IDs.
- Important symbols: `struct lsm_prop_bpf` with conditional `u32 secid`.
- Dependencies/integration: enabled only under `CONFIG_BPF_LSM`.
- Risks/study notes: same config-shaped layout caveat as other `lsm_prop_*` fragments.
